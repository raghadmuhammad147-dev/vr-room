[VirtualRoom.html](https://github.com/user-attachments/files/36409106/VirtualRoom.html)

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Virtual Room with A-Frame</title>
  <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
</head>

<body>
  <a-scene background="color: #E8E1D5">

    <!-- Floor -->
    <a-box position="0 -0.05 -2"
      width="5.5" height="0.12" depth="4.5"
      color="#C9B59A">
    </a-box>

    <!-- Back Wall -->
    <a-box position="0 1.5 -4.25"
      width="5.5" height="3" depth="0.12"
      color="#D6CBB8">
    </a-box>

    <!-- Left Wall -->
    <a-box position="-2.75 1.5 -2"
      width="0.12" height="3" depth="4.5"
      color="#B8C9C2">
    </a-box>

    <!-- Right Wall -->
    <a-box position="2.75 1.5 -2"
      width="0.12" height="3" depth="4.5"
      color="#B8C9C2">
    </a-box>

    <!-- Chair -->
    <a-entity id="chair" position="0 0 -2">

      <!-- Seat -->
      <a-box position="0 0.55 0"
        width="1.2" height="0.12" depth="1.1"
        color="#397B78">
      </a-box>

      <!-- Backrest -->
      <a-box position="0 1.1 -0.5"
        width="1.2" height="1.1" depth="0.12"
        color="#397B78">
      </a-box>

      <!-- Legs -->
      <a-box position="-0.5 0.275 -0.45"
        width="0.12" height="0.55" depth="0.12"
        color="#805B43">
      </a-box>

      <a-box position="0.5 0.275 -0.45"
        width="0.12" height="0.55" depth="0.12"
        color="#805B43">
      </a-box>

      <a-box position="-0.5 0.275 0.45"
        width="0.12" height="0.55" depth="0.12"
        color="#805B43">
      </a-box>

      <a-box position="0.5 0.275 0.45"
        width="0.12" height="0.55" depth="0.12"
        color="#805B43">
      </a-box>

    </a-entity>

    <!-- Camera -->
    <a-camera position="0 1.6 0"
      look-controls
      wasd-controls="acceleration: 18">
    </a-camera>

  </a-scene>
</body>
</html>
