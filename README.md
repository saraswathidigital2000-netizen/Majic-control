<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hand Tracking Magic</title>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils"></script>
    <style>
        body { margin: 0; overflow: hidden; background: #000; font-family: sans-serif; }
        #video_input { display: none; } /* Hide raw video */
        #output_canvas { width: 100vw; height: 100vh; transform: scaleX(-1); } /* Mirror view */
        .ui { position: absolute; top: 20px; left: 20px; color: gold; z-index: 10; pointer-events: none; }
    </style>
</head>
<body>

    <div class="ui">
        <h1>✨ Magic Hand Tracker</h1>
        <p>Point your index finger at the camera to cast magic.</p>
    </div>

    <video id="video_input"></video>
    <canvas id="output_canvas"></canvas>

    <script>
        const videoElement = document.getElementById('video_input');
        const canvasElement = document.getElementById('output_canvas');
        const canvasCtx = canvasElement.getContext('2d');

        function onResults(results) {
            // Set canvas size to match window
            canvasElement.width = window.innerWidth;
            canvasElement.height = window.innerHeight;

            canvasCtx.save();
            canvasCtx.clearRect(0, 0, canvasElement.width, canvasElement.height);

            // Draw the video frame (optional background)
            canvasCtx.globalAlpha = 0.3;
            canvasCtx.drawImage(results.image, 0, 0, canvasElement.width, canvasElement.height);
            canvasCtx.globalAlpha = 1.0;

            if (results.multiHandLandmarks) {
                for (const landmarks of results.multiHandLandmarks) {
                    // Landmark 8 is the TIP of the Index Finger
                    const indexTip = landmarks[8];
                    const x = indexTip.x * canvasElement.width;
                    const y = indexTip.y * canvasElement.height;

                    // Draw the Magic Sparkle
                    drawMagic(x, y);
                }
            }
            canvasCtx.restore();
        }

        function drawMagic(x, y) {
            const gradient = canvasCtx.createRadialGradient(x, y, 0, x, y, 30);
            gradient.addColorStop(0, 'rgba(255, 215, 0, 1)'); // Gold
            gradient.addColorStop(0.5, 'rgba(255, 100, 0, 0.5)'); // Orange
            gradient.addColorStop(1, 'rgba(0, 0, 0, 0)');

            canvasCtx.fillStyle = gradient;
            canvasCtx.beginPath();
            canvasCtx.arc(x, y, 40, 0, 2 * Math.PI);
            canvasCtx.fill();

            // Add some "twinkle" particles
            for(let i=0; i<5; i++) {
                canvasCtx.fillStyle = "white";
                canvasCtx.fillRect(x + (Math.random()-0.5)*80, y + (Math.random()-0.5)*80, 4, 4);
            }
        }

        const hands = new Hands({
            locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
        });

        hands.setOptions({
            maxNumHands: 2,
            modelComplexity: 1,
            minDetectionConfidence: 0.5,
            minTrackingConfidence: 0.5
        });

        hands.onResults(onResults);

        const camera = new Camera(videoElement, {
            onFrame: async () => {
                await hands.send({image: videoElement});
            },
            width: 1280,
            height: 720
        });
        camera.start();
    </script>
</body>
</html>
# Majic-control
Hand majic control
