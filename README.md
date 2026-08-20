# -GTA6-<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>محاكي المدينة ثلاثي الأبعاد - سرعة فائقة وحركة الماوس</title>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background: #000;
            font-family: Tahoma, sans-serif;
            user-select: none;
        }
        #ui {
            position: absolute;
            top: 15px;
            right: 15px;
            color: #fff;
            background: rgba(0, 0, 0, 0.85);
            padding: 15px;
            border-radius: 10px;
            font-size: 14px;
            line-height: 1.6;
            border: 2px solid #444;
            pointer-events: none;
        }
        #minimap-container {
            position: absolute;
            bottom: 20px;
            left: 20px;
            width: 150px;
            height: 150px;
            background: rgba(0, 0, 0, 0.7);
            border: 3px solid #666;
            border-radius: 50%;
            overflow: hidden;
        }
        #minimapCanvas {
            width: 100%;
            height: 100%;
        }
        #crosshair {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: white;
            font-size: 20px;
            pointer-events: none;
        }
    </style>
    <!-- استدعاء مكتبة Three.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>

<div id="ui">
    <div>المال: $<span id="money">0</span></div>
    <div>الحالة: <span id="status" style="color: #4CAF50;">حر طليق</span></div>
    <div>الشرطة: <span id="wanted" style="color: yellow;">⭐ 0</span></div>
    <hr style="border-color: #555;">
    <small>التحكم: W A S D للحركة | حرّك الماوس لتوجيه الكاميرا (انقر بالشاشة أولاً)</small>
</div>

<div id="crosshair">+</div>

<div id="minimap-container">
    <canvas id="minimapCanvas" width="150" height="150"></canvas>
</div>

<script>
    // 1. إعداد المشهد
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x0b0b1a);

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    // الإضاءة
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
    dirLight.position.set(20, 40, 20);
    scene.add(dirLight);

    // الأرضية
    const floorGeo = new THREE.PlaneGeometry(150, 150);
    const floorMat = new THREE.MeshStandardMaterial({ color: 0x1a1a1a });
    const floor = new THREE.Mesh(floorGeo, floorMat);
    floor.rotation.x = -Math.PI / 2;
    scene.add(floor);

    // المباني
    const buildings = [];
    function spawnBuilding(x, z, w, h, d, color) {
        const geo = new THREE.BoxGeometry(w, h, d);
        const mat = new THREE.MeshStandardMaterial({ color: color });
        const bld = new THREE.Mesh(geo, mat);
        bld.position.set(x, h / 2, z);
        scene.add(bld);
        buildings.push({ x, z, w, d });
    }

    for (let x = -50; x <= 50; x += 30) {
        for (let z = -50; z <= 50; z += 30) {
            if (Math.abs(x) > 10 || Math.abs(z) > 10) {
                spawnBuilding(x, z, 20, 15 + Math.random() * 20, 20, 0x2b2b3d);
            }
        }
    }

    // اللاعب (سريع جداً)
    const playerGeo = new THREE.BoxGeometry(1, 2, 1);
    const playerMat = new THREE.MeshStandardMaterial({ color: 0xff5722 });
    const player = new THREE.Mesh(playerGeo, playerMat);
    player.position.set(0, 1, 0);
    scene.add(player);

    // المهمة
    const missionGeo = new THREE.BoxGeometry(1.2, 1.2, 1.2);
    const missionMat = new THREE.MeshStandardMaterial({ color: 0xFFD700 });
    const missionObj = new THREE.Mesh(missionGeo, missionMat);
    missionObj.position.set(15, 0.6, 15);
    scene.add(missionObj);

    // سيارة الشرطة
    const policeGeo = new THREE.BoxGeometry(2, 1.2, 3.5);
    const policeMat = new THREE.MeshStandardMaterial({ color: 0x0055ff });
    const policeCar = new THREE.Mesh(policeGeo, policeMat);
    policeCar.position.set(-30, 0.6, -30);
    scene.add(policeCar);

    const mmCanvas = document.getElementById('minimapCanvas');
    const mmCtx = mmCanvas.getContext('2d');

    let money = 0;
    let wantedLevel = 0;
    let keys = {};
    let cameraAngle = 0; // زاوية دوران الكاميرا بالماوس

    // تفعيل قفل الماوس لتحريك الكاميرا بحرية مثل الألعاب الحقيقية
    window.addEventListener('click', () => {
        document.body.requestPointerLock();
    });

    window.addEventListener('mousemove', (e) => {
        if (document.pointerLockElement === document.body) {
            cameraAngle -= e.movementX * 0.003; // حركة الماوس الأفقية تدير الرؤية
        }
    });

    window.addEventListener('keydown', (e) => {
        keys[e.key.toLowerCase()] = true;
        keys[e.code] = true;
    });
    window.addEventListener('keyup', (e) => {
        keys[e.key.toLowerCase()] = false;
        keys[e.code] = false;
    });

    const speed = 0.45; // سرعة فائقة للاعب

    function updateGame() {
        let moveX = 0;
        let moveZ = 0;

        // حساب اتجاه الحركة بناءً على زاوية رؤية الكاميرا الحالية
        if (keys['w'] || keys['أ'] || keys['arrowup']) {
            moveX -= Math.sin(cameraAngle) * speed;
            moveZ -= Math.cos(cameraAngle) * speed;
        }
        if (keys['s'] || keys['س'] || keys['arrowdown']) {
            moveX += Math.sin(cameraAngle) * speed;
            moveZ += Math.cos(cameraAngle) * speed;
        }
        if (keys['a'] || keys['ش'] || keys['arrowleft']) {
            moveX -= Math.cos(cameraAngle) * speed;
            moveZ += Math.sin(cameraAngle) * speed;
        }
        if (keys['d'] || keys['ي'] || keys['arrowright']) {
            moveX += Math.cos(cameraAngle) * speed;
            moveZ -= Math.sin(cameraAngle) * speed;
        }

        let nextX = player.position.x + moveX;
        let nextZ = player.position.z + moveZ;

        // فحص الاصطدام بالمباني
        let collided = false;
        for (let b of buildings) {
            if (nextX > b.x - b.w/2 - 0.6 && nextX < b.x + b.w/2 + 0.6 &&
                nextZ > b.z - b.d/2 - 0.6 && nextZ < b.z + b.d/2 + 0.6) {
                collided = true;
                break;
            }
        }

        if (!collided) {
            player.position.x = nextX;
            player.position.z = nextZ;
        }

        // توجيه وجهة اللاعب مع الكاميرا
        player.rotation.y = cameraAngle;

        // جمع المهام والأموال
        let distToMission = player.position.distanceTo(missionObj.position);
        if (distToMission < 2) {
            money += 500;
            wantedLevel = Math.min(5, wantedLevel + 1);
            document.getElementById('money').innerText = money;
            document.getElementById('wanted').innerText = "⭐".repeat(wantedLevel);
            document.getElementById('status').innerText = "الشرطة تطاردك!";
            document.getElementById('status').style.color = "red";

            missionObj.position.set(
                (Math.random() - 0.5) * 80,
                0.6,
                (Math.random() - 0.5) * 80
            );
        }

        // حركة الشرطة
        if (wantedLevel > 0) {
            let policeSpeed = 0.2 + (wantedLevel * 0.04);
            policeCar.lookAt(player.position.x, policeCar.position.y, player.position.z);
            policeCar.translateZ(policeSpeed);
        }

        // ضبط الكاميرا من الخلف تدور مع الماوس
        const camDist = 7;
        camera.position.x = player.position.x + Math.sin(cameraAngle) * camDist;
        camera.position.y = player.position.y + 3.5;
        camera.position.z = player.position.z + Math.cos(cameraAngle) * camDist;
        camera.lookAt(player.position.x, player.position.y + 1, player.position.z);

        drawMiniMap();
    }

    function drawMiniMap() {
        mmCtx.clearRect(0, 0, mmCanvas.width, mmCanvas.height);
        const scale = 1.2;
        const centerX = mmCanvas.width / 2;
        const centerY = mmCanvas.height / 2;

        mmCtx.fillStyle = '#444';
        buildings.forEach(b => {
            let bx = centerX + (b.x - player.position.x) * scale;
            let bz = centerY + (b.z - player.position.z) * scale;
            mmCtx.fillRect(bx - 4, bz - 4, 8, 8);
        });

        let mx = centerX + (missionObj.position.x - player.position.x) * scale;
        let mz = centerY + (missionObj.position.z - player.position.z) * scale;
        mmCtx.fillStyle = '#FFD700';
        mmCtx.beginPath();
        mmCtx.arc(mx, mz, 4, 0, Math.PI * 2);
        mmCtx.fill();

        if (wantedLevel > 0) {
            let px = centerX + (policeCar.position.x - player.position.x) * scale;
            let pz = centerY + (policeCar.position.z - player.position.z) * scale;
            mmCtx.fillStyle = 'blue';
            mmCtx.beginPath();
            mmCtx.arc(px, pz, 4, 0, Math.PI * 2);
            mmCtx.fill();
        }

        mmCtx.fillStyle = '#ff5722';
        mmCtx.beginPath();
        mmCtx.arc(centerX, centerY, 5, 0, Math.PI * 2);
        mmCtx.fill();
    }

    function animate() {
        requestAnimationFrame(animate);
        updateGame();
        renderer.render(scene, camera);
    }

    animate();

    window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
    });
</script>

</body>
</html>
