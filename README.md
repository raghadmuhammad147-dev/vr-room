
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Virtual Room - Assignment 05</title>

  <script src="https://aframe.io/releases/1.6.0/aframe.min.js"></script>

  <style>
    body { margin: 0; font-family: Arial, sans-serif; }

    #panel {
      position: fixed;
      z-index: 9999;
      top: 8px;
      left: 8px;
      color: white;
      background: #172b39;
      padding: 10px;
      border-radius: 8px;
      max-width: 95%;
    }

    button {
      padding: 9px;
      margin: 3px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    #status {
      display: block;
      margin-top: 6px;
      font-size: 13px;
    }
  </style>
</head>

<body>

<div id="panel">

  <span id="design">
    <button onclick="color('#C66B50')">Terracotta Chair</button>
    <button onclick="color('#1E3A5F')">Navy Blue Chair</button>

    <button onclick="moveChair(-1)">Layout A</button>
    <button onclick="moveChair(1)">Layout B</button>

    <button onclick="wall('#8FAF91')">Sage Green Wall</button>
    <button onclick="wall('#E8DCC8')">Warm Beige Wall</button>

    <button onclick="resetRoom()">Reset</button>
  </span>

  <button id="enter">Enter VR</button>
  <button id="exit" hidden>Exit VR</button>
  <button id="reset" hidden>Recenter</button>

  <span id="status">Normal view</span>
</div>

<a-scene vr-mode-ui="enabled: false"
         background="color: #D9E8F0">

  <!-- Floor -->
  <a-box position="0 -0.05 -2"
         width="5" height="0.1" depth="4"
         color="#D8C2A8">
  </a-box>

  <!-- Back Wall -->
  <a-box id="backWall"
         position="0 1.5 -4"
         width="5" height="3" depth="0.1"
         color="#E8DCC8">
  </a-box>

  <!-- Side Walls -->
  <a-box position="-2.5 1.5 -2"
         width="0.1" height="3" depth="4"
         color="#C5D0C9">
  </a-box>

  <a-box position="2.5 1.5 -2"
         width="0.1" height="3" depth="4"
         color="#C5D0C9">
  </a-box>

  <!-- Chair -->
  <a-entity id="chair" position="0 0 -2">

    <!-- Seat -->
    <a-box class="chairColor"
           position="0 0.5 0"
           width="1" height="0.1" depth="1"
           color="#C66B50">
    </a-box>

    <!-- Backrest -->
    <a-box class="chairColor"
           position="0 1 -0.45"
           width="1" height="1" depth="0.1"
           color="#C66B50">
    </a-box>

    <!-- Legs -->
    <a-box class="chairColor"
           position="-0.4 0.25 -0.4"
           width="0.1" height="0.5" depth="0.1"
           color="#C66B50">
    </a-box>

    <a-box class="chairColor"
           position="0.4 0.25 -0.4"
           width="0.1" height="0.5" depth="0.1"
           color="#C66B50">
    </a-box>

    <a-box class="chairColor"
           position="-0.4 0.25 0.4"
           width="0.1" height="0.5" depth="0.1"
           color="#C66B50">
    </a-box>

    <a-box class="chairColor"
           position="0.4 0.25 0.4"
           width="0.1" height="0.5" depth="0.1"
           color="#C66B50">
    </a-box>

  </a-entity>

  <!-- Camera -->
  <a-camera id="view"
            position="0 1.6 0"
            look-controls="magicWindowTrackingEnabled: false"
            wasd-controls="acceleration: 18">
  </a-camera>

</a-scene>

<script>

// Chair colour
function color(c) {
  document.querySelectorAll(".chairColor").forEach(e => {
    e.setAttribute("color", c);
  });
}

// Layout A and Layout B
function moveChair(x) {
  document.querySelector("#chair").setAttribute(
    "position", { x: x, y: 0, z: -2 }
  );
}

// Wall colour
function wall(c) {
  document.querySelector("#backWall").setAttribute("color", c);
}

// Reset
function resetRoom() {
  color("#C66B50");
  moveChair(0);
  wall("#E8DCC8");
}

// VR Elements
const scene = document.querySelector("a-scene");
const view = document.querySelector("#view");

const enter = document.querySelector("#enter");
const exit = document.querySelector("#exit");
const reset = document.querySelector("#reset");
const status = document.querySelector("#status");

scene.addEventListener("loaded", () => {

  const T = AFRAME.THREE;
  const renderer = scene.renderer;
  const stereo = new T.StereoCamera();

  stereo.eyeSep = 0.064;
  stereo.aspect = 0.5;

  const original = renderer.render.bind(renderer);
  const size = new T.Vector2();

  let active = false;
  let saved;
  let raw = null;
  let reference = null;

  const euler = new T.Euler();
  const q = new T.Quaternion();
  const z = new T.Vector3(0, 0, 1);

  const fix = new T.Quaternion(
    -Math.sqrt(0.5), 0, 0, Math.sqrt(0.5)
  );

  const rad = T.MathUtils.degToRad;

  // Phone orientation tracking
  function orientation(e) {

    if (e.alpha == null || e.beta == null || e.gamma == null) {
      return;
    }

    const angle =
      screen.orientation?.angle ?? window.orientation ?? 0;

    euler.set(
      rad(e.beta),
      rad(e.alpha),
      -rad(e.gamma),
      "YXZ"
    );

    raw = new T.Quaternion()
      .setFromEuler(euler)
      .multiply(fix)
      .multiply(
        q.setFromAxisAngle(z, -rad(angle))
      );

    if (!reference) {
      reference = raw.clone();
      status.textContent = "Tracking active";
    }

    view.object3D.quaternion.copy(
      saved.rotation.clone().multiply(
        reference.clone().invert().multiply(raw)
      )
    );
  }

  // Split-screen stereo rendering
  renderer.render = function(world, camera) {

    if (!active || camera !== scene.camera) {
      return original(world, camera);
    }

    camera.updateMatrixWorld(true);
    stereo.update(camera);

    renderer.getSize(size);

    const w = Math.floor(size.x / 2);
    const h = size.y;

    renderer.setScissorTest(true);

    // Left eye
    renderer.setViewport(0, 0, w, h);
    renderer.setScissor(0, 0, w, h);
    original(world, stereo.cameraL);

    // Right eye
    renderer.setViewport(w, 0, size.x - w, h);
    renderer.setScissor(w, 0, size.x - w, h);
    original(world, stereo.cameraR);

    renderer.setScissorTest(false);
    renderer.setViewport(0, 0, size.x, h);
  };

  // Enter VR
  enter.onclick = async () => {

    if (!window.isSecureContext) {
      status.textContent = "Use HTTPS for sensors";
      return;
    }

    if (!window.DeviceOrientationEvent) {
      status.textContent = "Orientation unavailable";
      return;
    }

    try {
      if (
        typeof DeviceOrientationEvent.requestPermission === "function" &&
        await DeviceOrientationEvent.requestPermission() !== "granted"
      ) {
        status.textContent = "Permission denied";
        return;
      }
    } catch (e) {
      status.textContent = "Sensor permission failed";
      return;
    }

    saved = {
      rotation: view.object3D.quaternion.clone()
    };

    reference = null;
    raw = null;

    view.setAttribute("look-controls", "enabled", false);
    view.setAttribute("wasd-controls", "enabled", false);

    active = true;

    document.querySelector("#design").hidden = true;
    enter.hidden = true;
    exit.hidden = false;
    reset.hidden = false;

    status.textContent =
      "Waiting for sensor data; hold phone horizontally";

    window.addEventListener("deviceorientation", orientation);
  };

  // Recenter
  reset.onclick = () => {
    if (raw) {
      reference = raw.clone();
      status.textContent = "View recentered";
    }
  };

  // Exit VR
  exit.onclick = () => {

    active = false;

    window.removeEventListener(
      "deviceorientation", orientation
    );

    view.object3D.quaternion.copy(saved.rotation);

    view.setAttribute("look-controls", "enabled", true);
    view.setAttribute("wasd-controls", "enabled", true);

    document.querySelector("#design").hidden = false;

    enter.hidden = false;
    exit.hidden = true;
    reset.hidden = true;

    status.textContent = "Normal view";
  };

});

</script>

</body>
</html>


