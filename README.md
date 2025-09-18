<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI 에어컨 3D 시뮬레이터</title>
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Phosphor Icons CDN -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;900&display=swap" rel="stylesheet">

    <!-- Three.js CDN -->
    <script async src="https://unpkg.com/es-module-shims@1.6.3/dist/es-module-shims.js"></script>
    <script type="importmap">
    {
        "imports": {
            "three": "https://cdn.jsdelivr.net/npm/three@0.157.0/build/three.module.js",
            "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.157.0/examples/jsm/"
        }
    }
    </script>

    <style>
        body { font-family: 'Inter', sans-serif; }
        .glass-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(25px);
            -webkit-backdrop-filter: blur(25px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        .control-button, .feature-button {
            background: rgba(255, 255, 255, 0.1); transition: all 0.2s ease-in-out; border: 1px solid rgba(255, 255, 255, 0.2);
        }
        .control-button:hover, .feature-button:hover {
            background: rgba(255, 255, 255, 0.2); transform: translateY(-2px); box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        .active-button { background: rgba(99, 102, 241, 0.7); color: white; border-color: rgba(99, 102, 241, 0.8); }
        .power-button.active { background: rgba(99, 102, 241, 1); box-shadow: 0 0 20px rgba(99, 102, 241, 0.8); }
        .controller-off .control-button:not(#powerBtn), .controller-off .feature-button, .controller-off .temp-control-btn { pointer-events: none; opacity: 0.3; }
        #simulation-container { min-height: 400px; }
        #ai-log p {
            font-size: 0.8rem;
            padding: 4px 8px;
            border-radius: 6px;
            background: rgba(0,0,0,0.2);
            margin-bottom: 6px;
            display: flex;
            align-items: center;
        }
        #ai-log p i { margin-right: 6px; font-size: 1rem; color: #a5b4fc; }
    </style>
</head>
<body class="bg-gray-900 text-white overflow-hidden h-screen">

    <div class="flex flex-col lg:flex-row h-screen">
        <!-- 3D 시뮬레이션 뷰 -->
        <div id="simulation-container" class="flex-grow w-full lg:w-2/3 h-1/2 lg:h-full relative">
            <div id="simulation-info" class="absolute top-4 left-4 glass-card p-3 rounded-lg text-sm z-10">
                <p>실내 온도: <span id="sim-temp" class="font-bold">28.0</span>°C</p>
                <p>실내 습도: <span id="sim-humidity" class="font-bold">55</span>%</p>
                <p>사용자: <span id="sim-people" class="font-bold">1명</span></p>
                <p>창문 상태: <span id="sim-window" class="font-bold text-green-400">닫힘</span></p>
                <p>조명: <span id="sim-light" class="font-bold text-yellow-300">켜짐</span></p>
                <p>AI 상태: <span id="ai-mode-display" class="font-bold">AI 활성화</span></p>
            </div>
            <div id="simulation-controls" class="absolute bottom-4 left-4 glass-card p-2 rounded-lg text-xs flex gap-2 z-10">
                <button id="add-person-btn" class="bg-indigo-500/50 hover:bg-indigo-500/80 p-2 rounded"><i class="ph-fill ph-plus"></i> 사람 추가</button>
                <button id="remove-person-btn" class="bg-indigo-500/50 hover:bg-indigo-500/80 p-2 rounded"><i class="ph-fill ph-minus"></i> 사람 제거</button>
                <button id="toggle-window-btn" class="bg-indigo-500/50 hover:bg-indigo-500/80 p-2 rounded"><i class="ph-fill ph-house-line"></i> 창문 열기</button>
                <button id="toggle-light-btn" class="bg-indigo-500/50 hover:bg-indigo-500/80 p-2 rounded"><i class="ph-fill ph-lightbulb"></i> 조명 끄기</button>
                <button id="toggle-time-btn" class="bg-indigo-500/50 hover:bg-indigo-500/80 p-2 rounded"><i class="ph-fill ph-clock"></i> 밤으로</button>
            </div>
        </div>

        <!-- 컨트롤러 UI & AI 로그 -->
        <div class="w-full lg:max-w-sm p-4 bg-black bg-opacity-20 flex flex-col gap-4 overflow-y-auto">
            <!-- 컨트롤러 -->
            <div id="controller" class="controller-off w-full mx-auto rounded-3xl p-6 glass-card shadow-2xl transition-all duration-500">
                <div class="flex justify-between items-center mb-4 text-white">
                    <div><span class="text-xs opacity-70">실내</span><p class="font-bold"><span id="indoorTemp">26.5</span>°C / <span id="indoorHumidity">55</span>%</p></div>
                    <div><span class="text-xs opacity-70">실외</span><p class="font-bold"><span id="outdoorTemp">30.2</span>°C / <i class="ph-fill ph-sun text-yellow-300"></i></p></div>
                </div>
                <div class="text-center my-6 text-white">
                    <span id="currentModeDisplay" class="block text-lg font-medium opacity-80 mb-1">냉방</span>
                    <div class="flex items-center justify-center space-x-4">
                        <button id="tempDownBtn" class="temp-control-btn p-2 rounded-full text-3xl transition hover:bg-white/20 active:scale-90"><i class="ph-fill ph-minus-circle"></i></button>
                        <h1 class="text-7xl font-black tracking-tighter"><span id="setTemp">24</span><span class="text-5xl align-top opacity-80">°C</span></h1>
                        <button id="tempUpBtn" class="temp-control-btn p-2 rounded-full text-3xl transition hover:bg-white/20 active:scale-90"><i class="ph-fill ph-plus-circle"></i></button>
                    </div>
                    <span id="fanSpeedDisplay" class="block text-sm font-medium opacity-70 mt-2">바람세기: 자동</span>
                </div>
                <div class="grid grid-cols-4 gap-3 text-white text-center">
                    <button id="powerBtn" class="control-button flex flex-col items-center p-3 rounded-xl power-button"><i class="ph-fill ph-power text-xl"></i><span class="text-xs mt-1">전원</span></button>
                    <button id="modeBtn" class="control-button flex flex-col items-center p-3 rounded-xl"><i class="ph-fill ph-snowflake text-xl"></i><span class="text-xs mt-1">모드</span></button>
                    <button id="fanSpeedBtn" class="control-button flex flex-col items-center p-3 rounded-xl"><i class="ph-fill ph-wind text-xl"></i><span class="text-xs mt-1">바람세기</span></button>
                    <button id="aiFeaturesBtn" class="feature-button flex flex-col items-center p-3 rounded-xl border-indigo-400 ring-2 ring-indigo-500/50 hover:bg-indigo-500/40"><i class="ph-fill ph-magic-wand text-xl"></i><span class="text-xs mt-1">AI 기능</span></button>
                </div>
            </div>
            <!-- AI 판단 로그 -->
            <div class="glass-card p-4 rounded-xl flex-grow">
                <h3 class="font-bold mb-2 flex items-center"><i class="ph-fill ph-brain mr-2"></i>AI 학습 및 판단 로그</h3>
                <div id="ai-log" class="h-48 overflow-y-auto pr-2"></div>
            </div>
        </div>
    </div>
    
    <!-- AI 기능 모달 -->
    <div id="aiModal" class="fixed inset-0 bg-black bg-opacity-70 backdrop-blur-sm flex items-center justify-center p-4 hidden z-50">
        <div class="glass-card p-6 rounded-xl w-full max-w-sm flex flex-col gap-4">
            <h2 class="text-xl font-bold">AI 기능 설정</h2>
            <div class="flex items-center justify-between">
                <span class="text-white/80">AI 자동 제어</span>
                <button id="aiToggleBtn" class="px-4 py-2 rounded-lg transition-colors bg-indigo-500/70 text-white">활성화</button>
            </div>
            <div class="flex items-center justify-between">
                <span class="text-white/80">쾌적 수면 모드</span>
                <button id="sleepModeBtn" class="px-4 py-2 rounded-lg transition-colors bg-gray-600/50 text-white/50">비활성화</button>
            </div>
            <div class="flex items-center justify-between">
                <span class="text-white/80">에코 절전 모드</span>
                <button id="ecoModeBtn" class="px-4 py-2 rounded-lg transition-colors bg-gray-600/50 text-white/50">비활성화</button>
            </div>
            <div class="flex items-center justify-between">
                <span class="text-white/80">실내 습도 자동 제습</span>
                <button id="dehumidifyBtn" class="px-4 py-2 rounded-lg transition-colors bg-gray-600/50 text-white/50">비활성화</button>
            </div>
            <button id="aiModalCloseBtn" class="mt-4 px-4 py-2 bg-white/10 rounded-lg hover:bg-white/20">닫기</button>
        </div>
    </div>

<script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    // --- 3D 시뮬레이션 설정 ---
    let scene, camera, renderer, controls;
    let acUnit, coldAirParticles, windowMesh;
    let room, sofa, coffeeTable, lamp, lightSource, people = [];
    let lightOn = true;
    const simulationContainer = document.getElementById('simulation-container');

    function createRoom() {
        const roomGroup = new THREE.Group();

        // Floor
        const floorGeo = new THREE.PlaneGeometry(10, 10);
        const floorMat = new THREE.MeshStandardMaterial({ color: 0x472412, side: THREE.DoubleSide });
        const floor = new THREE.Mesh(floorGeo, floorMat);
        floor.rotation.x = Math.PI / 2;
        floor.receiveShadow = true;
        roomGroup.add(floor);

        // Walls
        const wallMat = new THREE.MeshStandardMaterial({ color: 0xe0e0e0 });
        const wallBack = new THREE.Mesh(new THREE.PlaneGeometry(10, 6), wallMat);
        wallBack.position.z = -5;
        wallBack.position.y = 3;
        roomGroup.add(wallBack);

        const wallLeft = new THREE.Mesh(new THREE.PlaneGeometry(10, 6), wallMat);
        wallLeft.rotation.y = Math.PI / 2;
        wallLeft.position.x = -5;
        wallLeft.position.y = 3;
        roomGroup.add(wallLeft);

        const wallRight = new THREE.Mesh(new THREE.PlaneGeometry(10, 6), wallMat);
        wallRight.rotation.y = -Math.PI / 2;
        wallRight.position.x = 5;
        wallRight.position.y = 3;
        roomGroup.add(wallRight);

        // Sofa
        const sofaGeo = new THREE.BoxGeometry(4, 1, 1.5);
        const sofaMat = new THREE.MeshStandardMaterial({ color: 0x663300 });
        sofa = new THREE.Mesh(sofaGeo, sofaMat);
        sofa.position.set(0, 0.5, 3);
        roomGroup.add(sofa);

        // Coffee table
        const tableGeo = new THREE.CylinderGeometry(0.7, 0.7, 0.5, 32);
        const tableMat = new THREE.MeshStandardMaterial({ color: 0x331a00 });
        coffeeTable = new THREE.Mesh(tableGeo, tableMat);
        coffeeTable.position.set(0, 0.25, 1);
        roomGroup.add(coffeeTable);

        // Lamp (as a spotlight source)
        const lampGeo = new THREE.CylinderGeometry(0.1, 0.1, 2, 8);
        const lampMat = new THREE.MeshStandardMaterial({ color: 0x888888 });
        lamp = new THREE.Mesh(lampGeo, lampMat);
        lamp.position.set(-4, 1, -4);
        roomGroup.add(lamp);
        
        lightSource = new THREE.SpotLight(0xffffee, 1.5);
        lightSource.position.set(-4, 3, -4);
        lightSource.angle = Math.PI / 4;
        lightSource.penumbra = 0.5;
        lightSource.decay = 2;
        lightSource.distance = 100;
        lightSource.target.position.set(-4, 0, -4);
        lightSource.castShadow = true;
        roomGroup.add(lightSource);

        return roomGroup;
    }

    function init3D() {
        scene = new THREE.Scene();
        scene.background = new THREE.Color(0x111827);

        camera = new THREE.PerspectiveCamera(75, simulationContainer.clientWidth / simulationContainer.clientHeight, 0.1, 1000);
        camera.position.set(5, 4, 8);

        renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(simulationContainer.clientWidth, simulationContainer.clientHeight);
        renderer.setPixelRatio(window.devicePixelRatio);
        renderer.shadowMap.enabled = true;
        simulationContainer.appendChild(renderer.domElement);
        
        controls = new OrbitControls(camera, renderer.domElement);
        controls.enableDamping = true;

        // Lighting
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
        scene.add(ambientLight);
        const directionalLight = new THREE.DirectionalLight(0xffffff, 0.5);
        directionalLight.position.set(10, 10, 5);
        directionalLight.castShadow = true;
        scene.add(directionalLight);

        // Room and furniture
        room = createRoom();
        scene.add(room);
        
        // 에어컨
        const acGeo = new THREE.BoxGeometry(1.5, 0.5, 0.3);
        const acMat = new THREE.MeshStandardMaterial({ color: 0xffffff });
        acUnit = new THREE.Mesh(acGeo, acMat);
        acUnit.position.set(0, 3, -4.8);
        acUnit.castShadow = true;
        scene.add(acUnit);
        
        // 창문 (투명한 Plane)
        const windowGeo = new THREE.PlaneGeometry(3, 2.5);
        const windowMat = new THREE.MeshBasicMaterial({ color: 0x87ceeb, transparent: true, opacity: 0.5 });
        windowMesh = new THREE.Mesh(windowGeo, windowMat);
        windowMesh.position.set(0, 3, 4.9);
        scene.add(windowMesh);

        // 찬바람 파티클
        const particleGeo = new THREE.BufferGeometry();
        const vertices = [];
        for (let i = 0; i < 200; i++) {
            vertices.push(
                (Math.random() - 0.5) * 1.4,
                Math.random() * -3,
                (Math.random() - 0.5) * 0.5
            );
        }
        particleGeo.setAttribute('position', new THREE.Float32BufferAttribute(vertices, 3));
        const particleMat = new THREE.PointsMaterial({ color: 0x87cefa, size: 0.05, transparent: true, opacity: 0.7 });
        coldAirParticles = new THREE.Points(particleGeo, particleMat);
        coldAirParticles.position.copy(acUnit.position).y -= 0.3;
        coldAirParticles.visible = false;
        scene.add(coldAirParticles);

        window.addEventListener('resize', onWindowResize);
    }
    
    function onWindowResize() {
        camera.aspect = simulationContainer.clientWidth / simulationContainer.clientHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(simulationContainer.clientWidth, simulationContainer.clientHeight);
    }

    // --- 시뮬레이션 상태 및 로직 ---
    const simState = {
        roomTemp: 28.0,
        roomHumidity: 55,
        outsideTemp: 30.2,
        peopleCount: 1,
        userActivity: 'resting', // resting, active
        windowOpen: false,
        timeOfDay: 'day', // day, night
        lastAiDecisionTime: 0
    };
    const acState = {
        power: false,
        temp: 24,
        mode: 'cool',
        fanSpeed: 'auto',
        ai: true,
        sleepMode: false,
        ecoMode: false,
        dehumidify: false,
        userTempPreference: 24
    };

    const aiLog = document.getElementById('ai-log');
    function logAiDecision(icon, message) {
        const p = document.createElement('p');
        p.innerHTML = `<i class="ph-fill ph-${icon}"></i> ${message}`;
        aiLog.insertBefore(p, aiLog.firstChild);
        if (aiLog.children.length > 20) aiLog.removeChild(aiLog.lastChild);
    }

    function runAISimulation(time) {
        if (!acState.power || !acState.ai) return;

        if (time - simState.lastAiDecisionTime < 5000) return; // 5초마다 판단
        simState.lastAiDecisionTime = time;

        const currentTemp = simState.roomTemp;
        const targetTemp = acState.temp;
        const tempDelta = currentTemp - targetTemp;

        // Rule 1: 창문 열림 감지 시 자동 전원 OFF (에너지 절약)
        if (simState.windowOpen) {
            acState.power = false;
            logAiDecision('windows-logo', '창문 열림 감지. 에너지 절약을 위해 작동을 중지합니다.');
            updateUI();
            return;
        }

        // Rule 2: 쾌적 수면 모드 (수면 시 서서히 온도 올리기)
        if (acState.sleepMode && simState.timeOfDay === 'night' && acState.temp < 26) {
             acState.temp += 1;
             logAiDecision('moon', `수면 모드 활성화: 쾌적한 수면을 위해 목표 온도를 ${acState.temp}°C로 조절합니다.`);
        }

        // Rule 3: 에코 모드 (설정 온도 1°C 올리기)
        if (acState.ecoMode && currentTemp > 24) {
            acState.temp = Math.max(acState.temp, 26);
            logAiDecision('leaf', '에코 모드 활성화: 절전을 위해 목표 온도를 26°C 이상으로 유지합니다.');
        }

        // Rule 4: 사람 수에 따른 냉방 강화/약화
        if (simState.peopleCount > 2 && tempDelta > 1) {
            acState.fanSpeed = 'high';
            logAiDecision('users', `사람 수 ${simState.peopleCount}명 감지: 빠르게 냉방하기 위해 바람세기를 강으로 변경합니다.`);
        } else if (simState.peopleCount < 2 && acState.fanSpeed === 'high') {
            acState.fanSpeed = 'auto';
            logAiDecision('user', '사람 수가 적습니다: 바람세기를 자동으로 복귀합니다.');
        }
        
        // Rule 5: 사용자 활동량 감지 (격렬한 활동 시 터보 모드)
        if (simState.userActivity === 'active' && currentTemp > targetTemp + 0.5) {
            acState.temp = Math.min(acState.temp, 22);
            acState.fanSpeed = 'turbo';
            logAiDecision('person-simple-run', '사용자 활동량 증가 감지: 쾌적함을 위해 목표 온도를 낮춥니다.');
        } else if (simState.userActivity === 'resting' && currentTemp < targetTemp - 0.5) {
            acState.temp = acState.userTempPreference;
            acState.fanSpeed = 'auto';
            logAiDecision('person-simple-walk', `사용자 휴식 감지: 사용자의 선호 온도인 ${acState.temp}°C로 복귀합니다.`);
        }

        // Rule 6: 실내 온도가 너무 높을 때 (열대야 모드)
        if (currentTemp > 30) {
            acState.temp = 23;
            acState.fanSpeed = 'turbo';
            logAiDecision('thermometer-hot', '실내 온도가 매우 높습니다: 터보 냉방으로 빠르게 온도를 낮춥니다.');
        }

        // Rule 7: 설정 온도 도달 시 바람세기 조절
        if (Math.abs(tempDelta) < 0.5 && acState.fanSpeed !== 'low') {
            acState.fanSpeed = 'low';
            logAiDecision('check-circle', '설정 온도 근접: 에너지 효율을 위해 바람세기를 약으로 변경합니다.');
        }

        // Rule 8: 고습도 감지 시 제습 모드 권장
        if (simState.roomHumidity > 70 && !acState.dehumidify) {
            logAiDecision('cloud-rain', '습도가 높습니다: 쾌적한 실내 환경을 위해 제습 모드 전환을 권장합니다.');
        }

        // Rule 9: 제습 모드 활성화
        if (acState.dehumidify && simState.roomHumidity > 50) {
            simState.roomHumidity -= 1.0;
            logAiDecision('cloud-arrow-down', '제습 모드 활성화: 실내 습도를 쾌적하게 조절 중입니다.');
        }

        // Rule 10: 환기 권장 (사람 수가 많고 환기가 필요할 때)
        if (simState.peopleCount > 2 && simState.roomHumidity > 60 && !simState.windowOpen) {
            logAiDecision('door', '공기 질 저하 감지: 환기를 위해 창문을 열 것을 권장합니다.');
        }

        // Rule 11: 사용자 수동 조작 학습
        if (acState.power && Math.abs(currentTemp - acState.temp) > 0.5) {
            acState.userTempPreference = acState.temp;
            logAiDecision('graduation-cap', `사용자 선호 온도 학습: 새로운 쾌적 온도는 ${acState.userTempPreference}°C 입니다.`);
        }
    
        // Rule 12: 바람세기 조절
        if (acState.fanSpeed === 'auto' && tempDelta > 2) {
            acState.fanSpeed = 'medium';
            logAiDecision('wind', '실내외 온도차 감지: 빠른 냉방을 위해 바람세기를 중으로 조절합니다.');
        }

        // Rule 13: 자동 OFF (장시간 외출 시)
        // (가상 시뮬레이션이므로, 사용자가 1명이고 활동이 없는 상태가 10초 이상 지속되면 외출로 간주)
        if (simState.peopleCount === 0) {
            acState.power = false;
            logAiDecision('sign-out', '장시간 외출 감지: 에너지 절약을 위해 시스템을 종료합니다.');
            updateUI();
            return;
        }

        // Rule 14: 목표 온도에 따른 절전
        if (acState.temp >= 26) {
            logAiDecision('leaf-circle', '목표 온도가 높습니다: 절전 모드가 자동으로 활성화됩니다.');
            acState.ecoMode = true;
        } else {
             acState.ecoMode = false;
        }

        // Rule 15: 일광 감지 (야간에 전력 소모 감소)
        if (simState.timeOfDay === 'night' && acState.temp <= 23) {
            acState.temp = 24;
            logAiDecision('moon-stars', '야간 모드: 수면을 위해 목표 온도를 24°C로 조절합니다.');
        }

        // Rule 16: 적정 습도 유지
        if (acState.dehumidify && simState.roomHumidity < 50) {
            acState.dehumidify = false;
            logAiDecision('drop-half-bottom', '적정 습도 도달: 제습 기능을 비활성화합니다.');
        }

        // Rule 17: 사용자가 많고 더울 때 온도 자동 낮춤
        if (simState.peopleCount > 2 && currentTemp > 28) {
            acState.temp = 23;
            logAiDecision('user-plus', '다수 사용자 감지: 쾌적한 환경을 위해 온도를 23°C로 조절합니다.');
        }

        // Rule 18: 바람세기 단계별 조절
        const fanSpeeds = ['auto', 'low', 'medium', 'high', 'turbo'];
        if (acState.power) {
            const tempDiff = simState.roomTemp - acState.temp;
            if (tempDiff > 3) acState.fanSpeed = 'turbo';
            else if (tempDiff > 2) acState.fanSpeed = 'high';
            else if (tempDiff > 1) acState.fanSpeed = 'medium';
            else if (tempDiff < -1) acState.fanSpeed = 'low';
            else acState.fanSpeed = 'auto';
            if (fanSpeeds.indexOf(acState.fanSpeed) > 1) {
                logAiDecision('thermometer', `온도차 감지: 바람세기를 ${acState.fanSpeed}로 조절합니다.`);
            }
        }

        // Rule 19: 미세먼지 감지 (가상)
        if (Math.random() < 0.05 && simState.timeOfDay === 'day') { // 5% 확률로 미세먼지 발생
            logAiDecision('wind', '미세먼지 발생 감지: 공기청정 기능을 활성화합니다.');
        }

        // Rule 20: AI 상태 유지
        logAiDecision('check', `현재 상태: 온도 ${simState.roomTemp.toFixed(1)}°C, 목표 ${acState.temp}°C. 바람세기: ${acState.fanSpeed}`);
        updateUI();
    }

    function updateSimulation() {
        // 실내 온도 변화 시뮬레이션
        const heatGain = (simState.outsideTemp - simState.roomTemp) * 0.0005;
        const peopleHeat = simState.peopleCount * 0.005;
        const activityHeat = simState.userActivity === 'active' ? 0.01 : 0;
        const windowHeat = simState.windowOpen ? (simState.outsideTemp - simState.roomTemp) * 0.005 : 0;

        let coolingEffect = 0;
        if (acState.power && acState.mode === 'cool') {
            coolingEffect = (acState.temp - simState.roomTemp) * 0.001;
            if (acState.fanSpeed === 'high') coolingEffect *= 1.5;
            if (acState.fanSpeed === 'turbo') coolingEffect *= 2.0;
        }

        simState.roomTemp += heatGain + peopleHeat + activityHeat + windowHeat + coolingEffect;
        if (acState.dehumidify) simState.roomHumidity -= (simState.roomHumidity - 45) * 0.005;
        else simState.roomHumidity += (70 - simState.roomHumidity) * 0.001;
        
        // UI 업데이트
        document.getElementById('sim-temp').textContent = simState.roomTemp.toFixed(1);
        document.getElementById('sim-humidity').textContent = simState.roomHumidity.toFixed(0);
        document.getElementById('indoorTemp').textContent = simState.roomTemp.toFixed(1);
        document.getElementById('indoorHumidity').textContent = simState.roomHumidity.toFixed(0);

        // 3D 비주얼 업데이트
        const heatFactor = (simState.roomTemp - 20) / 15;
        const colorFactor = Math.max(0.1, 1 - heatFactor);
        const roomColor = new THREE.Color().setHSL(0.6, 1, colorFactor);
        room.children[1].material.color = roomColor; // back wall
        room.children[2].material.color = roomColor; // left wall
        room.children[3].material.color = roomColor; // right wall
        
        coldAirParticles.visible = acState.power;
        if(acState.power && acState.mode === 'cool'){
            const positions = coldAirParticles.geometry.attributes.position.array;
            for(let i=1; i<positions.length; i+=3){
                positions[i] -= 0.02 * (['low','auto','medium','high','turbo'].indexOf(acState.fanSpeed) + 1);
                if(positions[i] < -3) positions[i] = 0;
            }
            coldAirParticles.geometry.attributes.position.needsUpdate = true;
        }
    }


    // --- UI 컨트롤러 로직 ---
    const powerBtn = document.getElementById('powerBtn');
    const tempDisplay = document.getElementById('setTemp');
    const tempUpBtn = document.getElementById('tempUpBtn');
    const tempDownBtn = document.getElementById('tempDownBtn');
    const aiFeaturesBtn = document.getElementById('aiFeaturesBtn');
    const aiModal = document.getElementById('aiModal');
    const aiToggleBtn = document.getElementById('aiToggleBtn');
    const sleepModeBtn = document.getElementById('sleepModeBtn');
    const ecoModeBtn = document.getElementById('ecoModeBtn');
    const dehumidifyBtn = document.getElementById('dehumidifyBtn');

    function updateUI() {
        powerBtn.classList.toggle('active', acState.power);
        document.getElementById('controller').classList.toggle('controller-off', !acState.power);
        tempDisplay.textContent = acState.temp;
        document.getElementById('fanSpeedDisplay').textContent = `바람세기: ${acState.fanSpeed === 'auto' ? '자동' : acState.fanSpeed === 'low' ? '약' : acState.fanSpeed === 'medium' ? '중' : acState.fanSpeed === 'high' ? '강' : '터보'}`;
        
        aiToggleBtn.textContent = acState.ai ? '활성화' : '비활성화';
        aiToggleBtn.classList.toggle('bg-indigo-500/70', acState.ai);
        aiToggleBtn.classList.toggle('bg-gray-600/50', !acState.ai);
        
        sleepModeBtn.textContent = acState.sleepMode ? '활성화' : '비활성화';
        sleepModeBtn.classList.toggle('bg-indigo-500/70', acState.sleepMode);
        sleepModeBtn.classList.toggle('bg-gray-600/50', !acState.sleepMode);
        
        ecoModeBtn.textContent = acState.ecoMode ? '활성화' : '비활성화';
        ecoModeBtn.classList.toggle('bg-indigo-500/70', acState.ecoMode);
        ecoModeBtn.classList.toggle('bg-gray-600/50', !acState.ecoMode);
        
        dehumidifyBtn.textContent = acState.dehumidify ? '활성화' : '비활성화';
        dehumidifyBtn.classList.toggle('bg-indigo-500/70', acState.dehumidify);
        dehumidifyBtn.classList.toggle('bg-gray-600/50', !acState.dehumidify);
        
        document.getElementById('ai-mode-display').textContent = acState.ai ? 'AI 활성화' : '수동 모드';
    }
    
    powerBtn.addEventListener('click', () => {
        acState.power = !acState.power;
        if(acState.power) logAiDecision('power', '시스템이 시작되었습니다. AI가 환경 분석을 시작합니다.');
        else logAiDecision('power', '시스템이 꺼졌습니다.');
        updateUI();
    });
    tempUpBtn.addEventListener('click', () => { if(acState.temp < 30) acState.temp++; logAiDecision('pencil-simple', `사용자 수동 조작: ${acState.temp}°C로 설정.`); updateUI(); });
    tempDownBtn.addEventListener('click', () => { if(acState.temp > 18) acState.temp--; logAiDecision('pencil-simple', `사용자 수동 조작: ${acState.temp}°C로 설정.`); updateUI(); });

    aiFeaturesBtn.addEventListener('click', () => { aiModal.classList.remove('hidden'); });
    document.getElementById('aiModalCloseBtn').addEventListener('click', () => { aiModal.classList.add('hidden'); });
    
    aiToggleBtn.addEventListener('click', () => {
        acState.ai = !acState.ai;
        if(acState.ai) logAiDecision('magic-wand', 'AI 자동 제어가 활성화되었습니다.');
        else logAiDecision('magic-wand', 'AI 자동 제어가 비활성화되었습니다. 수동 모드로 전환합니다.');
        updateUI();
    });
    sleepModeBtn.addEventListener('click', () => {
        acState.sleepMode = !acState.sleepMode;
        if(acState.sleepMode) logAiDecision('moon', '수면 모드 활성화: 야간에 쾌적한 온도를 유지합니다.');
        else logAiDecision('moon', '수면 모드 비활성화.');
        updateUI();
    });
    ecoModeBtn.addEventListener('click', () => {
        acState.ecoMode = !acState.ecoMode;
        if(acState.ecoMode) logAiDecision('leaf', '에코 모드 활성화: 전력 소비를 최소화합니다.');
        else logAiDecision('leaf', '에코 모드 비활성화.');
        updateUI();
    });
    dehumidifyBtn.addEventListener('click', () => {
        acState.dehumidify = !acState.dehumidify;
        if(acState.dehumidify) logAiDecision('drop-half-bottom', '제습 모드 활성화: 실내 습도를 조절합니다.');
        else logAiDecision('drop-half-bottom', '제습 모드 비활성화.');
        updateUI();
    });

    document.getElementById('add-person-btn').addEventListener('click', () => {
        if (simState.peopleCount < 5) {
            simState.peopleCount++;
            document.getElementById('sim-people').textContent = `${simState.peopleCount}명`;
            logAiDecision('user-plus', `사람 1명이 추가되었습니다. 총 ${simState.peopleCount}명.`);
        }
    });
    document.getElementById('remove-person-btn').addEventListener('click', () => {
        if (simState.peopleCount > 0) {
            simState.peopleCount--;
            document.getElementById('sim-people').textContent = `${simState.peopleCount}명`;
            logAiDecision('user-minus', `사람 1명이 제거되었습니다. 총 ${simState.peopleCount}명.`);
        }
    });
    
    document.getElementById('toggle-window-btn').addEventListener('click', () => {
        simState.windowOpen = !simState.windowOpen;
        const winStatusEl = document.getElementById('sim-window');
        const btn = document.getElementById('toggle-window-btn');
        winStatusEl.textContent = simState.windowOpen ? '열림' : '닫힘';
        winStatusEl.classList.toggle('text-green-400', !simState.windowOpen);
        winStatusEl.classList.toggle('text-red-400', simState.windowOpen);
        btn.innerHTML = `<i class="ph-fill ph-house-line"></i> 창문 ${simState.windowOpen ? '닫기' : '열기'}`;
        windowMesh.material.opacity = simState.windowOpen ? 0.1 : 0.5;
    });

    document.getElementById('toggle-light-btn').addEventListener('click', () => {
        lightOn = !lightOn;
        lightSource.intensity = lightOn ? 1.5 : 0;
        document.getElementById('sim-light').textContent = lightOn ? '켜짐' : '꺼짐';
        document.getElementById('toggle-light-btn').innerHTML = `<i class="ph-fill ph-lightbulb"></i> 조명 ${lightOn ? '끄기' : '켜기'}`;
    });

    document.getElementById('toggle-time-btn').addEventListener('click', () => {
        if (simState.timeOfDay === 'day') {
            simState.timeOfDay = 'night';
            simState.outsideTemp = 25.0; // Simulate cooler night temperature
            scene.background.set(0x0a0a1a);
            document.getElementById('toggle-time-btn').innerHTML = `<i class="ph-fill ph-clock"></i> 낮으로`;
            logAiDecision('cloud-sun', '야간 시뮬레이션: 실외 온도가 낮아집니다.');
        } else {
            simState.timeOfDay = 'day';
            simState.outsideTemp = 30.2; // Simulate warmer day temperature
            scene.background.set(0x111827);
            document.getElementById('toggle-time-btn').innerHTML = `<i class="ph-fill ph-clock"></i> 밤으로`;
            logAiDecision('sun', '낮 시뮬레이션: 실외 온도가 높아집니다.');
        }
    });

    // --- 메인 애니메이션 루프 ---
    function animate(time) {
        requestAnimationFrame(animate);
        controls.update();
        
        updateSimulation();
        runAISimulation(time);
        
        renderer.render(scene, camera);
    }

    init3D();
    animate(0);
    updateUI();
</script>

</body>
</html>
