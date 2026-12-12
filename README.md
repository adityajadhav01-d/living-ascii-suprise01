<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Living ASCII Portrait</title>
  <style>
    body {
      margin: 0;
      background-color: #000;
      color: #fff;
      font-family: monospace;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
      overflow: hidden;
    }
    canvas {
      display: block;
    }
  </style>
</head>
<body>

  <canvas id="asciiCanvas"></canvas>

  <script>
    const canvas = document.getElementById('asciiCanvas');
    const ctx = canvas.getContext('2d');

    const chars = " .:-=+*#%@";
    let particles = [];
    let mouse = { x: -1000, y: -1000 };
    let time = 0;

    window.addEventListener('mousemove', (e) => {
      mouse.x = e.clientX;
      mouse.y = e.clientY;
    });
    window.addEventListener('touchmove', (e) => {
      mouse.x = e.touches[0].clientX;
      mouse.y = e.touches[0].clientY;
    });
    window.addEventListener('mouseleave', () => { mouse.x = -1000; mouse.y = -1000; });
    window.addEventListener('touchend', () => { mouse.x = -1000; mouse.y = -1000; });

    const img = new Image();
    img.src = 'photo.jpg.jpeg';
    img.onload = () => initAscii(img);

    function initAscii(img) {
      particles = [];
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;

      const step = 7;
      const cols = Math.floor(canvas.width / step);
      const rows = Math.floor(canvas.height / step);

      const imgAspect = img.width / img.height;
      const canvasAspect = cols / rows;

      let drawCols, drawRows, offsetX, offsetY;

      if (imgAspect > canvasAspect) {
        drawCols = cols;
        drawRows = Math.floor(cols / imgAspect);
      } else {
        drawRows = rows;
        drawCols = Math.floor(rows * imgAspect);
      }

      offsetX = Math.floor((cols - drawCols) / 2);
      offsetY = Math.floor((rows - drawRows) / 2);

      const tempCanvas = document.createElement('canvas');
      const tempCtx = tempCanvas.getContext('2d');
      tempCanvas.width = drawCols;
      tempCanvas.height = drawRows;
      tempCtx.drawImage(img, 0, 0, drawCols, drawRows);

      const imageData = tempCtx.getImageData(0, 0, drawCols, drawRows).data;

      for (let y = 0; y < drawRows; y++) {
        for (let x = 0; x < drawCols; x++) {
          const index = (y * drawCols + x) * 4;
          const r = imageData[index];
          const g = imageData[index + 1];
          const b = imageData[index + 2];
          const a = imageData[index + 3];

          if (a > 128) {
            const brightness = (r + g + b) / 3;
            if (brightness > 20) {
              const charIndex = Math.floor((brightness / 255) * (chars.length - 1));
              particles.push({
                baseX: (x + offsetX) * step,
                baseY: (y + offsetY) * step,
                x: (x + offsetX) * step,
                y: (y + offsetY) * step,
                char: chars[charIndex],
                color: rgb(${r}, ${g}, ${b})
              });
            }
          }
        }
      }
    }

    function animate() {
      ctx.fillStyle = '#000';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.font = 'bold 8px monospace';
      time += 0.05;

      for (let i = 0; i < particles.length; i++) {
        const p = particles[i];
        const waveX = Math.sin(time + p.baseY * 0.03) * 1.5;
        const waveY = Math.cos(time + p.baseX * 0.03) * 1.5;

        const dx = mouse.x - p.baseX;
        const dy = mouse.y - p.baseY;
        const dist = Math.sqrt(dx * dx + dy * dy);
        const maxDist = 80;

        let pushX = 0, pushY = 0;
        if (dist < maxDist) {
          const force = (maxDist - dist) / maxDist;
          pushX = -(dx / dist) * force * 25;
          pushY = -(dy / dist) * force * 25;
        }

        p.x = p.baseX + waveX + pushX;
        p.y = p.baseY + waveY + pushY;

        ctx.fillStyle = p.color;
        ctx.fillText(p.char, p.x, p.y);
      }

      requestAnimationFrame(animate);
    }

    window.addEventListener('resize', () => {
      if (img.complete) initAscii(img);
    });

    animate();
  </script>
</body>
</html>
