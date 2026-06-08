<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>ChikoCraft - Demo Blok Gaya Chiko</title>
    <style>
        body { margin: 0; overflow: hidden; font-family: 'Comic Neue', 'Comic Sans MS', 'Chalkboard SE', cursive; }
        #info {
            position: absolute;
            top: 20px;
            left: 20px;
            background: rgba(0,0,0,0.7);
            color: #ffefd0;
            padding: 8px 15px;
            border-radius: 30px;
            pointer-events: none;
            z-index: 10;
            backdrop-filter: blur(5px);
            font-size: 14px;
            border-left: 4px solid #ffaa66;
        }
        #controls {
            position: absolute;
            bottom: 20px;
            left: 20px;
            background: rgba(0,0,0,0.6);
            color: #ffdd99;
            padding: 8px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
            pointer-events: none;
            font-family: monospace;
        }
        @keyframes cuteBounce {
            0% { transform: translateY(0); }
            100% { transform: translateY(-5px); }
        }
        .instruction {
            position: absolute;
            bottom: 20px;
            right: 20px;
            background: #ffaa66cc;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 12px;
            color: #3a2800;
            font-weight: bold;
            pointer-events: none;
        }
    </style>
</head>
<body>
    <div id="info">
        🧸 CHIKO WORLD 🧸 | Gaya chibi yang imut
    </div>
    <div id="controls">
        🎮 WASD → gerak | 🖱️ Klik kiri → tambah blok | 🖱️ Klik kanan → hapus blok
    </div>
    <div class="instruction">
        ✨ buat rumah chiko-mu ✨
    </div>

    <!-- Import Three.js dan tambahan -->
    <script type="importmap">
        {
            "imports": {
                "three": "https://unpkg.com/three@0.128.0/build/three.module.js",
                "three/addons/": "https://unpkg.com/three@0.128.0/examples/jsm/"
            }
        }
    </script>

    <script type="module">
        import * as THREE from 'three';
        import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
        import { CSS2DRenderer, CSS2DObject } from 'three/addons/renderers/CSS2DRenderer.js';

        // --- Setup Scene dengan nuansa chiko (pastel & hangat) ---
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0xffeedd);
        scene.fog = new THREE.FogExp2(0xffeedd, 0.008); // kabut lembut

        // Camera: sudut pandang main game orang pertama (kita pakai OrbitControls dengan sudut seperti minecraft isometrik)
        // Tapi biar mirip game, kita set kamera agak miring ke bawah, gaya chiko
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.set(12, 10, 12);
        camera.lookAt(0, 0, 0);
        
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.shadowMap.enabled = true; // bayangan lucu
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        document.body.appendChild(renderer.domElement);
        
        // CSS2DRenderer untuk label chibi di atas blok
        const labelRenderer = new CSS2DRenderer();
        labelRenderer.setSize(window.innerWidth, window.innerHeight);
        labelRenderer.domElement.style.position = 'absolute';
        labelRenderer.domElement.style.top = '0px';
        labelRenderer.domElement.style.left = '0px';
        labelRenderer.domElement.style.pointerEvents = 'none';
        document.body.appendChild(labelRenderer.domElement);
        
        // --- Kontrol Orbit biasa (biar bisa lihat semua sudut seperti game) ---
        const controls = new OrbitControls(camera, renderer.domElement);
        controls.enableDamping = true;
        controls.dampingFactor = 0.05;
        controls.screenSpacePanning = true; // untuk chiko world
        controls.maxPolarAngle = Math.PI / 2.4;
        controls.target.set(0, 3, 0);
        
        // --- Pencahayaan imut ---
        // Ambient light warna hangat
        const ambientLight = new THREE.AmbientLight(0xffcc99, 0.65);
        scene.add(ambientLight);
        
        // Main directional light (matahari)
        const sunLight = new THREE.DirectionalLight(0xfff5c4, 1.2);
        sunLight.position.set(8, 12, 5);
        sunLight.castShadow = true;
        sunLight.receiveShadow = true;
        sunLight.shadow.mapSize.width = 1024;
        sunLight.shadow.mapSize.height = 1024;
        sunLight.shadow.camera.near = 0.5;
        sunLight.shadow.camera.far = 25;
        sunLight.shadow.camera.left = -10;
        sunLight.shadow.camera.right = 10;
        sunLight.shadow.camera.top = 10;
        sunLight.shadow.camera.bottom = -10;
        scene.add(sunLight);
        
        // Fill light dari bawah (efek chibi)
        const fillLight = new THREE.PointLight(0xffaa88, 0.4);
        fillLight.position.set(0, -1, 0);
        scene.add(fillLight);
        
        // Back rim light
        const rimLight = new THREE.PointLight(0xffccaa, 0.5);
        rimLight.position.set(-3, 4, -5);
        scene.add(rimLight);
        
        // --- Ground / dasar rumput chiko dengan pola bintang kecil ---
        const groundMat = new THREE.MeshStandardMaterial({ color: 0xb5e3a0, roughness: 0.8, metalness: 0.1 });
        const groundPlane = new THREE.Mesh(new THREE.PlaneGeometry(30, 30), groundMat);
        groundPlane.rotation.x = -Math.PI / 2;
        groundPlane.position.y = -0.5;
        groundPlane.receiveShadow = true;
        scene.add(groundPlane);
        
        // Grid dekoratif (garis putus-putus chibi)
        const gridHelper = new THREE.GridHelper(32, 20, 0xffccaa, 0xddbb99);
        gridHelper.position.y = -0.4;
        gridHelper.material.transparent = true;
        gridHelper.material.opacity = 0.4;
        scene.add(gridHelper);
        
        // --- Blok database ---
        // Setiap blok adalah Mesh, disimpan dalam Map dengan key "x,y,z"
        const blocks = new Map();
        
        // Definisi tipe blok (warna-warna pastel chiko)
        const blockTypes = {
            grass: { color: 0xa8e68a, emissive: 0x448833, name: '🍃 Rumput' },
            dirt: { color: 0xd6b575, emissive: 0x442200, name: '🌱 Tanah' },
            wood: { color: 0xc9a87c, emissive: 0x553322, name: '🪵 Kayu' },
            leaf: { color: 0x8bc97f, emissive: 0x227722, name: '🍀 Daun' },
            brick: { color: 0xe3a87c, emissive: 0xaa5533, name: '🧱 Bata chiko' },
            glass: { color: 0xb5e5ff, emissive: 0x88aaff, transparent: true, opacity: 0.7, name: '✨ Kaca' },
            flower: { color: 0xffb7c5, emissive: 0xff77aa, name: '🌸 Bunga' }
        };
        
        // Fungsi membuat blok dengan gaya chibi (rounded edge? pakai cube dengan material glossy)
        function createBlock(type, x, y, z) {
            const def = blockTypes[type];
            if (!def) return null;
            const material = new THREE.MeshStandardMaterial({
                color: def.color,
                emissive: def.emissive,
                emissiveIntensity: 0.15,
                roughness: 0.3,
                metalness: 0.05,
                transparent: def.transparent || false,
                opacity: def.opacity || 1
            });
            const geometry = new THREE.BoxGeometry(0.96, 0.96, 0.96); // sedikit celah agar terlihat seperti blok terpisah
            const cube = new THREE.Mesh(geometry, material);
            cube.position.set(x, y, z);
            cube.castShadow = true;
            cube.receiveShadow = true;
            cube.userData = { type, originalPos: { x, y, z } };
            
            // Tambahkan label chibi (CSS2D)
            const div = document.createElement('div');
            div.textContent = def.name;
            div.style.backgroundColor = 'rgba(255,235,200,0.9)';
            div.style.color = '#774422';
            div.style.fontSize = '10px';
            div.style.fontWeight = 'bold';
            div.style.padding = '2px 6px';
            div.style.borderRadius = '30px';
            div.style.border = '1px solid #ffbb88';
            div.style.fontFamily = "'Comic Neue', 'Comic Sans MS', cursive";
            div.style.whiteSpace = 'nowrap';
            div.style.boxShadow = '0 2px 6px rgba(0,0,0,0.2)';
            div.style.backdropFilter = 'blur(4px)';
            const label = new CSS2DObject(div);
            label.position.set(x, y + 0.6, z);
            cube.add(label); // label ikut bergerak bersama cube
            
            return cube;
        }
        
        // Menambahkan blok ke scene dan map
        function addBlock(type, x, y, z) {
            const key = `${x},${y},${z}`;
            if (blocks.has(key)) return false;
            const block = createBlock(type, x, y, z);
            if (!block) return false;
            scene.add(block);
            blocks.set(key, block);
            return true;
        }
        
        function removeBlock(x, y, z) {
            const key = `${x},${y},${z}`;
            const block = blocks.get(key);
            if (block) {
                scene.remove(block);
                // cleanup material & geometry optional
                blocks.delete(key);
                return true;
            }
            return false;
        }
        
        // --- Membuat dunia awal yang lucu ---
        // Lapisan tanah dasar (y = 0)
        for (let i = -5; i <= 5; i++) {
            for (let j = -5; j <= 5; j++) {
                if (Math.random() > 0.1) addBlock('grass', i, 0, j);
                if (Math.random() > 0.7) addBlock('flower', i, 1, j);
            }
        }
        // Tambah pohon chiko sederhana
        function addTree(cx, cz) {
            addBlock('wood', cx, 1, cz);
            addBlock('wood', cx, 2, cz);
            addBlock('leaf', cx, 3, cz);
            addBlock('leaf', cx+1, 3, cz);
            addBlock('leaf', cx-1, 3, cz);
            addBlock('leaf', cx, 4, cz);
            addBlock('leaf', cx, 2.2, cz+1);
            addBlock('leaf', cx, 2.2, cz-1);
        }
        addTree(3, 3);
        addTree(-3, 2);
        addTree(2, -3);
        addTree(-2, -2);
        
        // Rumah chiko sederhana
        addBlock('brick', 0, 1, 4);
        addBlock('brick', 1, 1, 4);
        addBlock('brick', -1, 1, 4);
        addBlock('brick', 0, 2, 4);
        addBlock('brick', 1, 2, 4);
        addBlock('glass', 0, 3, 4);
        addBlock('glass', 1, 3, 4);
        addBlock('wood', 0, 2, 5);
        addBlock('wood', 1, 2, 5);
        
        // Meja dan bangku sederhana
        addBlock('wood', 2, 1, 1);
        addBlock('wood', 2, 2, 1);
        addBlock('wood', 2, 1, 2);
        
        // Beberapa batu hiasan di tanah
        for (let i = 0; i < 30; i++) {
            const rx = Math.floor(Math.random() * 12) - 6;
            const rz = Math.floor(Math.random() * 12) - 6;
            if (!blocks.has(`${rx},1,${rz}`) && blocks.has(`${rx},0,${rz}`)) {
                addBlock('dirt', rx, 1, rz);
            }
        }
        
        // --- Raycaster untuk interaksi (tambah/hapus blok) ---
        const raycaster = new THREE.Raycaster();
        const mouse = new THREE.Vector2();
        
        // Fungsi mendapatkan blok yang di-klik
        function getClickedBlock(event, addMode = true) {
            // hitung mouse pos
            mouse.x = (event.clientX / renderer.domElement.clientWidth) * 2 - 1;
            mouse.y = -(event.clientY / renderer.domElement.clientHeight) * 2 + 1;
            
            raycaster.setFromCamera(mouse, camera);
            const intersects = raycaster.intersectObjects(Array.from(blocks.values()));
            if (intersects.length === 0) return null;
            
            const hit = intersects[0];
            const block = hit.object;
            const pos = block.userData.originalPos || { x: block.position.x, y: block.position.y, z: block.position.z };
            
            if (!addMode) {
                // mode hapus: langsung return blok
                return { block, pos, face: hit.face };
            } else {
                // mode tambah: cari wajah yang kena, lalu posisi baru di luar face
                const face = hit.face;
                const normal = face.normal;
                let newX = pos.x, newY = pos.y, newZ = pos.z;
                if (normal.x > 0.5) newX = pos.x + 1;
                else if (normal.x < -0.5) newX = pos.x - 1;
                else if (normal.y > 0.5) newY = pos.y + 1;
                else if (normal.y < -0.5) newY = pos.y - 1;
                else if (normal.z > 0.5) newZ = pos.z + 1;
                else if (normal.z < -0.5) newZ = pos.z - 1;
                
                // batasan area agar tidak terlalu jauh
                if (Math.abs(newX) > 12 || newY > 6 || newY < 0 || Math.abs(newZ) > 12) return null;
                return { addPos: { x: newX, y: newY, z: newZ } };
            }
        }
        
        // Event klik kiri (tambah blok) & kanan (hapus)
        window.addEventListener('click', (event) => {
            if (event.button === 0) {
                const result = getClickedBlock(event, true);
                if (result && result.addPos) {
                    const { x, y, z } = result.addPos;
                    if (!blocks.has(`${x},${y},${z}`)) {
                        // pilih tipe random lucu (70% grass, sisanya bunga/kayu)
                        let type = 'grass';
                        const rand = Math.random();
                        if (rand < 0.2) type = 'flower';
                        else if (rand < 0.35) type = 'wood';
                        else if (rand < 0.45) type = 'brick';
                        else if (rand < 0.55) type = 'glass';
                        else type = 'grass';
                        addBlock(type, x, y, z);
                    }
                }
            }
        });
        
        window.addEventListener('contextmenu', (event) => {
            event.preventDefault();
            const result = getClickedBlock(event, false);
            if (result && result.block) {
                const { x, y, z } = result.pos;
                removeBlock(x, y, z);
            }
            return false;
        });
        
        // --- Animasi idle: buat bunga/daun sedikit bergoyang (efek chiko)---
        // Kumpulkan blok yang punya tipe flower atau leaf untuk efek ringan
        const wobblyBlocks = [];
        setInterval(() => {
            for (let [key, block] of blocks.entries()) {
                const type = block.userData.type;
                if (type === 'flower' || type === 'leaf') {
                    // efek rotasi kecil random
                    if (!block.userData.originalRot) {
                        block.userData.originalRot = block.rotation.y;
                    }
                    const targetRot = (Math.sin(Date.now() * 0.003) * 0.1);
                    block.rotation.y = targetRot;
                    // efek bouncing kecil di sumbu y
                    block.position.y = block.userData.originalPos.y + Math.sin(Date.now() * 0.006) * 0.02;
                } else if (type === 'glass') {
                    // kilau transparan
                    const intensity = 0.15 + Math.sin(Date.now() * 0.01) * 0.1;
                    block.material.emissiveIntensity = intensity;
                }
            }
        }, 50);
        
        // --- Bintang-bintang chiko di langit (partikel)---
        const starGeometry = new THREE.BufferGeometry();
        const starCount = 600;
        const starPositions = new Float32Array(starCount * 3);
        for (let i = 0; i < starCount; i++) {
            starPositions[i*3] = (Math.random() - 0.5) * 200;
            starPositions[i*3+1] = (Math.random() * 30) + 8;
            starPositions[i*3+2] = (Math.random() - 0.5) * 120 - 40;
        }
        starGeometry.setAttribute('position', new THREE.BufferAttribute(starPositions, 3));
        const starMaterial = new THREE.PointsMaterial({ color: 0xffdd99, size: 0.12, transparent: true, opacity: 0.7 });
        const stars = new THREE.Points(starGeometry, starMaterial);
        scene.add(stars);
        
        // Awan gemoy (beberapa bola transparan)
        const cloudMat = new THREE.MeshStandardMaterial({ color: 0xfff5e6, emissive: 0xffccaa, transparent: true, opacity: 0.85 });
        const cloudGroup = new THREE.Group();
        const cloudPositions = [[-4, 9, -3], [2, 8.5, -2], [5, 9.5, -1], [-1, 9, -4], [3, 9, 2]];
        cloudPositions.forEach(pos => {
            const cloudPart = new THREE.Mesh(new THREE.SphereGeometry(0.8, 16, 16), cloudMat);
            cloudPart.position.set(pos[0], pos[1], pos[2]);
            cloudGroup.add(cloudPart);
            const cloudPart2 = new THREE.Mesh(new THREE.SphereGeometry(0.6, 16, 16), cloudMat);
            cloudPart2.position.set(pos[0]+0.7, pos[1]-0.2, pos[2]-0.3);
            cloudGroup.add(cloudPart2);
            const cloudPart3 = new THREE.Mesh(new THREE.SphereGeometry(0.6, 16, 16), cloudMat);
            cloudPart3.position.set(pos[0]-0.6, pos[1]-0.1, pos[2]+0.2);
            cloudGroup.add(cloudPart3);
        });
        scene.add(cloudGroup);
        
        // --- Animasi awan bergerak lambat ---
        let cloudTime = 0;
        
        // --- Karakter chiko sederhana (patung imut) ---
        const chikoGroup = new THREE.Group();
        const bodyMat = new THREE.MeshStandardMaterial({ color: 0xffccaa, emissive: 0xdd8866, emissiveIntensity: 0.2 });
        const body = new THREE.Mesh(new THREE.CylinderGeometry(0.6, 0.7, 1.0, 16), bodyMat);
        body.position.y = 0.5;
        body.castShadow = true;
        chikoGroup.add(body);
        
        const headMat = new THREE.MeshStandardMaterial({ color: 0xffddbb, emissive: 0xffaa77 });
        const head = new THREE.Mesh(new THREE.SphereGeometry(0.55, 32, 32), headMat);
        head.position.y = 1.05;
        head.castShadow = true;
        chikoGroup.add(head);
        
        const eyeMat = new THREE.MeshStandardMaterial({ color: 0x000000 });
        const leftEye = new THREE.Mesh(new THREE.SphereGeometry(0.12, 24, 24), eyeMat);
        leftEye.position.set(-0.2, 1.2, 0.55);
        const rightEye = new THREE.Mesh(new THREE.SphereGeometry(0.12, 24, 24), eyeMat);
        rightEye.position.set(0.2, 1.2, 0.55);
        chikoGroup.add(leftEye);
        chikoGroup.add(rightEye);
        
        const hatMat = new THREE.MeshStandardMaterial({ color: 0xdd8866 });
        const hat = new THREE.Mesh(new THREE.ConeGeometry(0.7, 0.4, 8), hatMat);
        hat.position.y = 1.45;
        hat.castShadow = true;
        chikoGroup.add(hat);
        
        chikoGroup.position.set(-2.5, -0.2, 3.2);
        scene.add(chikoGroup);
        
        // animasi chiko sedikit bergerak
        let time = 0;
        
        // --- Loop Animasi utama ---
        function animate() {
            requestAnimationFrame(animate);
            time += 0.015;
            // Gerakan chiko kecil (meloncat-loncat imut)
            chikoGroup.position.y = -0.2 + Math.sin(time * 4) * 0.03;
            chikoGroup.rotation.y = Math.sin(time * 1.2) * 0.1;
            
            // Awan bergerak perlahan
            cloudTime += 0.002;
            cloudGroup.position.x = Math.sin(cloudTime * 0.1) * 0.8;
            cloudGroup.position.z = Math.sin(cloudTime * 0.15) * 0.5;
            
            // Bintang berkedip
            starMaterial.opacity = 0.6 + Math.sin(time * 0.7) * 0.2;
            
            // Update kontrol orbit
            controls.update(); // ini penting agar kamera tetap bisa digerakkan
            
            renderer.render(scene, camera);
            labelRenderer.render(scene, camera);
        }
        
        animate();
        
        // Responsif resize
        window.addEventListener('resize', onWindowResize, false);
        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
            labelRenderer.setSize(window.innerWidth, window.innerHeight);
        }
        
        // Pesan sambutan di console
        console.log('%c✨ ChikoCraft siap! bangun duniamu ✨', 'color: #ffaa66; font-size: 16px; font-weight: bold;');
    </script>
</body>
</html>
