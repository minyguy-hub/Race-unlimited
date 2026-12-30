<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Infinite Luxury City Racer</title>
  <style>
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    body { margin: 0; overflow: hidden; background: #090d1a; font-family: system-ui, sans-serif; color: #fff; }
    #hud {
      position: fixed; top: 14px; left: 14px; right: 14px;
      display: flex; justify-content: space-between; align-items: flex-start;
      pointer-events: none; z-index: 10;
    }
    .panel {
      background: rgba(9, 13, 26, 0.72); border: 1px solid rgba(250, 204, 21, 0.55);
      border-radius: 10px; padding: 8px 14px; backdrop-filter: blur(4px);
    }
    .speed { font-size: 26px; font-weight: 800; color: #facc15; line-height: 1; }
    .sub { font-size: 11px; letter-spacing: 1px; color: #cbd5e1; margin-top: 2px; }
    #overlay {
      position: fixed; inset: 0; background: rgba(9, 13, 26, 0.86);
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      text-align: center; z-index: 20; padding: 20px;
    }
    h1 { margin: 0 0 8px; color: #facc15; font-size: 32px; letter-spacing: 1px; }
    p { margin: 0 0 18px; color: #cbd5e1; max-width: 380px; }
    .btn {
      padding: 13px 32px; font-size: 18px; font-weight: 700;
      background: linear-gradient(135deg, #facc15, #f59e0b); color: #090d1a;
      border: none; border-radius: 12px; cursor: pointer;
    }
    #mobileControls {
      position: fixed; bottom: 18px; left: 18px; right: 18px;
      display: flex; justify-content: space-between; align-items: flex-end;
      z-index: 15; pointer-events: none;
    }
    .steer { display: flex; gap: 10px; pointer-events: auto; }
    .ctrl {
      width: 62px; height: 62px; border-radius: 14px;
      background: rgba(255, 255, 255, 0.16); border: 2px solid rgba(255, 255, 255, 0.35);
      color: #fff; font-size: 22px; font-weight: 700;
      display: flex; align-items: center; justify-content: center;
    }
    .boost {
      pointer-events: auto; width: 78px; height: 78px; border-radius: 50%;
      background: rgba(250, 204, 21, 0.78); border: 3px solid #fff;
      color: #090d1a; font-weight: 800; font-size: 13px;
      display: flex; align-items: center; justify-content: center;
    }
  </style>
</head>
<body>

  <div id="hud">
    <div class="panel">
      <div class="speed" id="speedEl">0</div>
      <div class="sub">KM/H</div>
    </div>
    <div class="panel" style="text-align:right">
      <div class="speed" id="distEl">0 m</div>
      <div class="sub">DISTANCE</div>
    </div>
  </div>

  <div id="overlay">
    <h1 id="title">LUXURY CITY RACER</h1>
    <p id="subtitle">Infinite highway • Elevated metro & railways • Dodge traffic<br>PC: A/D or ◀/▶ to steer • W/SHIFT for Nitro<br>Mobile: Use touch buttons</p>
    <button class="btn" id="startBtn">DRIVE</button>
  </div>

  <div id="mobileControls">
    <div class="steer">
      <div class="ctrl" data-key="ArrowLeft">◀</div>
      <div class="ctrl" data-key="ArrowRight">▶</div>
    </div>
    <div class="boost" id="boostBtn">NITRO</div>
  </div>

  <script type="module">
    import * as THREE from 'https://unpkg.com/three@0.160.0/build/three.module.js';

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x0b1022);
    scene.fog = new THREE.FogExp2(0x0b1022, 0.0085);

    const camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.1, 260);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    document.body.appendChild(renderer.domElement);

    // Lighting
    scene.add(new THREE.AmbientLight(0xdbeafe, 0.75));
    const sun = new THREE.DirectionalLight(0xfef08a, 1.1);
    sun.position.set(30, 60, 20);
    scene.add(sun);

    // Shared materials
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.8 });
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xfacc15 });
    const sidewalkMat = new THREE.MeshStandardMaterial({ color: 0x475569, roughness: 0.9 });
    const railMat = new THREE.MeshStandardMaterial({ color: 0x94a3b8, metalness: 0.8, roughness: 0.3 });
    const viaductMat = new THREE.MeshStandardMaterial({ color: 0x334155 });
    const lampPoleMat = new THREE.MeshStandardMaterial({ color: 0x1f2937, metalness: 0.6 });
    const lampBulbMat = new THREE.MeshBasicMaterial({ color: 0xfef08a });
    const glassColors = [0x0ea5e9, 0x6366f1, 0x14b8a6, 0x334155, 0x1e293b];

    // Player Car
    function createCar(bodyColor) {
      const car = new THREE.Group();
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(1.9, 0.65, 4.2),
        new THREE.MeshStandardMaterial({ color: bodyColor, metalness: 0.75, roughness: 0.2 })
      );
      body.position.y = 0.55;
      const cabin = new THREE.Mesh(
        new THREE.BoxGeometry(1.5, 0.55, 2.0),
        new THREE.MeshStandardMaterial({ color: 0x0f172a, metalness: 0.9, roughness: 0.1 })
      );
      cabin.position.set(0, 1.05, -0.2);

      // Headlights & Taillights
      const hlMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
      const tlMat = new THREE.MeshBasicMaterial({ color: 0xef4444 });
      [-0.65, 0.65].forEach(x => {
        const hl = new THREE.Mesh(new THREE.BoxGeometry(0.35, 0.15, 0.1), hlMat);
        hl.position.set(x, 0.55, -2.12);
        const tl = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.15, 0.1), tlMat);
        tl.position.set(x, 0.6, 2.12);
        car.add(hl, tl);
      });

      // Wheels
      const wheelGeo = new THREE.CylinderGeometry(0.35, 0.35, 0.3, 12);
      const wheelMat = new THREE.MeshStandardMaterial({ color: 0x0a0a0a });
      [[-0.95, -1.2], [0.95, -1.2], [-0.95, 1.2], [0.95, 1.2]].forEach(([x, z]) => {
        const w = new THREE.Mesh(wheelGeo, wheelMat);
        w.rotation.z = Math.PI / 2;
        w.position.set(x, 0.35, z);
        car.add(w);
      });

      car.add(body, cabin);
      return car;
    }

    const playerCar = createCar(0xfacc15);
    scene.add(playerCar);

    // Infinite City Chunk Generator
    const CHUNK_LEN = 40;
    const NUM_CHUNKS = 9;
    const chunks = [];

    function buildChunk(zStart) {
      const g = new THREE.Group();
      g.position.z = zStart;

      // Highway road
      const road = new THREE.Mesh(new THREE.PlaneGeometry(18, CHUNK_LEN), roadMat);
      road.rotation.x = -Math.PI / 2;
      g.add(road);

      // Lane dividers
      for (let z = -CHUNK_LEN / 2 + 4; z < CHUNK_LEN / 2; z += 8) {
        [-3, 3].forEach(x => {
          const dash = new THREE.Mesh(new THREE.PlaneGeometry(0.22, 3.6), lineMat);
          dash.rotation.x = -Math.PI / 2;
          dash.position.set(x, 0.02, z);
          g.add(dash);
        });
      }

      // Sidewalks
      [-11.5, 11.5].forEach(x => {
        const sw = new THREE.Mesh(new THREE.BoxGeometry(5, 0.3, CHUNK_LEN), sidewalkMat);
        sw.position.set(x, 0.15, 0);
        g.add(sw);
      });

      // Ground railway track on the far right (x = 15.8)
      [-0.7, 0.7].forEach(dx => {
        const rail = new THREE.Mesh(new THREE.BoxGeometry(0.15, 0.18, CHUNK_LEN), railMat);
        rail.position.set(15.8 + dx, 0.1, 0);
        g.add(rail);
      });
      for (let z = -CHUNK_LEN / 2 + 2; z < CHUNK_LEN / 2; z += 2.5) {
        const sleeper = new THREE.Mesh(new THREE.BoxGeometry(2.2, 0.08, 0.4), viaductMat);
        sleeper.position.set(15.8, 0.05, z);
        g.add(sleeper);
      }

      // Elevated Metro Viaduct on the left (x = -15.5, y = 9)
      const deck = new THREE.Mesh(new THREE.BoxGeometry(4.6, 0.9, CHUNK_LEN), viaductMat);
      deck.position.set(-15.5, 9, 0);
      g.add(deck);
      [-1.0, 1.0].forEach(dx => {
        const mRail = new THREE.Mesh(new THREE.BoxGeometry(0.15, 0.18, CHUNK_LEN), railMat);
        mRail.position.set(-15.5 + dx, 9.55, 0);
        g.add(mRail);
      });
      const pillar = new THREE.Mesh(new THREE.BoxGeometry(1.4, 9, 1.4), viaductMat);
      pillar.position.set(-15.5, 4.5, 0);
      g.add(pillar);

      // Street lamps & Luxury Skyscrapers
      [-10.2, 10.2].forEach(x => {
        const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.1, 5.2, 6), lampPoleMat);
        pole.position.set(x, 2.6, 0);
        const bulb = new THREE.Mesh(new THREE.SphereGeometry(0.28, 8, 8), lampBulbMat);
        bulb.position.set(x, 5.3, 0);
        g.add(pole, bulb);
      });

      // Skyscrapers & Neon Decor
      [-26, 26].forEach(sideX => {
        for (let i = 0; i < 2; i++) {
          const h = 18 + Math.random() * 34;
          const w = 10 + Math.random() * 6;
          const d = 14 + Math.random() * 4;
          const color = glassColors[Math.floor(Math.random() * glassColors.length)];
          const bldg = new THREE.Mesh(
            new THREE.BoxGeometry(w, h, d),
            new THREE.MeshStandardMaterial({ color, metalness: 0.65, roughness: 0.25 })
          );
          const bx = sideX + (sideX < 0 ? -Math.random() * 6 : Math.random() * 6);
          const bz = -CHUNK_LEN / 4 + i * (CHUNK_LEN / 2);
          bldg.position.set(bx, h / 2, bz);
          g.add(bldg);

          // Glowing golden/cyan trim band
          const band = new THREE.Mesh(
            new THREE.BoxGeometry(w + 0.25, 0.45, d + 0.25),
            new THREE.MeshBasicMaterial({ color: Math.random() > 0.5 ? 0xfacc15 : 0x38bdf8 })
          );
          band.position.set(bx, h - 1.5, bz);
          g.add(band);
        }
      });

      scene.add(g);
      return g;
    }

    for (let i = 0; i < NUM_CHUNKS; i++) {
      chunks.push(buildChunk(-i * CHUNK_LEN));
    }

    // Animated Elevated Metro Train
    const metroTrain = new THREE.Group();
    for (let i = 0; i < 4; i++) {
      const car = new THREE.Mesh(
        new THREE.BoxGeometry(3.2, 2.8, 11),
        new THREE.MeshStandardMaterial({ color: 0xe2e8f0, metalness: 0.5, roughness: 0.3 })
      );
      car.position.z = i * 11.6;
      const win = new THREE.Mesh(
        new THREE.BoxGeometry(3.3, 0.9, 9.6),
        new THREE.MeshBasicMaterial({ color: 0x38bdf8 })
      );
      win.position.set(0, 0.4, i * 11.6);
      metroTrain.add(car, win);
    }
    metroTrain.position.set(-15.5, 11.1, -180);
    scene.add(metroTrain);

    // Rival Traffic Cars
    const trafficColors = [0xef4444, 0x3b82f6, 0x22c55e, 0xa855f7, 0xffffff];
    const trafficLanes = [-6, 0, 6];
    const traffic = [];
    for (let i = 0; i < 5; i++) {
      const c = createCar(trafficColors[i % trafficColors.length]);
      c.position.set(trafficLanes[i % 3], 0, -50 - i * 48);
      scene.add(c);
      traffic.push({ mesh: c, speed: 14 + Math.random() * 10 });
    }

    // State & Controls
    let running = false;
    let speed = 28;
    let distance = 0;
    let carX = 0;
    const keys = {};

    const speedEl = document.getElementById('speedEl');
    const distEl = document.getElementById('distEl');
    const overlay = document.getElementById('overlay');
    const titleEl = document.getElementById('title');
    const startBtn = document.getElementById('startBtn');

    function startGame() {
      running = true;
      speed = 32;
      distance = 0;
      carX = 0;
      playerCar.position.set(0, 0, 0);
      traffic.forEach((t, i) => {
        t.mesh.position.set(trafficLanes[i % 3], 0, -60 - i * 52);
      });
      overlay.style.display = 'none';
    }

    function crash() {
      running = false;
      titleEl.textContent = 'CRASHED!';
      startBtn.textContent = 'DRIVE AGAIN';
      overlay.style.display = 'flex';
    }

    startBtn.addEventListener('click', startGame);
    window.addEventListener('keydown', e => keys[e.code] = true);
    window.addEventListener('keyup', e => keys[e.code] = false);

    document.querySelectorAll('.ctrl').forEach(btn => {
      const k = btn.dataset.key;
      btn.addEventListener('touchstart', e => { e.preventDefault(); keys[k] = true; });
      btn.addEventListener('touchend', e => { e.preventDefault(); keys[k] = false; });
    });
    const boostBtn = document.getElementById('boostBtn');
    boostBtn.addEventListener('touchstart', e => { e.preventDefault(); keys['ShiftLeft'] = true; });
    boostBtn.addEventListener('touchend', e => { e.preventDefault(); keys['ShiftLeft'] = false; });

    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      if (running) {
        const boosting = keys['ShiftLeft'] || keys['ShiftRight'] || keys['KeyW'] || keys['ArrowUp'];
        const targetSpeed = boosting ? 68 : 34;
        speed += (targetSpeed - speed) * Math.min(1, dt * 3);
        distance += speed * dt;

        // Steering
        const steerSpeed = 13 * dt;
        if (keys['ArrowLeft'] || keys['KeyA']) carX -= steerSpeed;
        if (keys['ArrowRight'] || keys['KeyD']) carX += steerSpeed;
        carX = Math.max(-7.5, Math.min(7.5, carX));
        playerCar.position.x = carX;
        playerCar.rotation.y = (keys['ArrowLeft'] || keys['KeyA']) ? 0.08 : (keys['ArrowRight'] || keys['KeyD']) ? -0.08 : 0;

        // Move infinite chunks toward player
        for (const ch of chunks) {
          ch.position.z += speed * dt;
          if (ch.position.z > CHUNK_LEN * 1.5) {
            ch.position.z -= NUM_CHUNKS * CHUNK_LEN;
          }
        }

        // Move elevated metro train
        metroTrain.position.z += (speed + 24) * dt;
        if (metroTrain.position.z > 80) metroTrain.position.z = -240;

        // Move & check traffic collisions
        for (const t of traffic) {
          t.mesh.position.z += (speed - t.speed) * dt;
          if (t.mesh.position.z > 18) {
            t.mesh.position.z = -220 - Math.random() * 60;
            t.mesh.position.x = trafficLanes[Math.floor(Math.random() * trafficLanes.length)];
          }
          const dx = Math.abs(t.mesh.position.x - playerCar.position.x);
          const dz = Math.abs(t.mesh.position.z - playerCar.position.z);
          if (dx < 1.7 && dz < 3.8) crash();
        }

        // Camera follow
        camera.position.set(carX * 0.65, 4.8, 10.5);
        camera.lookAt(carX * 0.4, 1.4, -18);

        speedEl.textContent = Math.round(speed * 3.6);
        distEl.textContent = Math.floor(distance) + ' m';
      }

      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
