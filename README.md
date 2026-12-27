# ickyVSyummyRussianEdition
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Speaking Club: Holiday Food Spinning Wheel</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: radial-gradient(circle at center, #1e1e2f 0%, #0f0f1a 100%);
            color: #f0f0f0;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        h1 {
            text-align: center;
            font-size: 2rem;
            margin-bottom: 8px;
            background: linear-gradient(45deg, #ffd700, #ffaa00);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .subtitle {
            text-align: center;
            color: #a0a0b0;
            margin-bottom: 18px;
            font-size: 0.95rem;
        }
        .wheel-wrapper {
            position: relative;
            width: min(88vmin, 620px);
            height: min(88vmin, 620px);
            margin-bottom: 20px;
        }
        .pointer {
            position: absolute;
            top: -12px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 18px solid transparent;
            border-right: 18px solid transparent;
            border-top: 38px solid #ffd700;
            filter: drop-shadow(0 0 12px rgba(255, 215, 0, 0.8));
            z-index: 10;
        }
        canvas {
            width: 100%;
            height: 100%;
            display: block;
            border-radius: 50%;
            box-shadow: 0 0 60px rgba(255, 215, 0, 0.15);
        }
        .spin-btn {
            background: linear-gradient(135deg, #ffd700, #f0a500);
            color: #1a1a2e;
            border: none;
            padding: 14px 46px;
            font-size: 1.15rem;
            font-weight: 800;
            border-radius: 60px;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 8px 30px rgba(255, 215, 0, 0.4);
            text-transform: uppercase;
            letter-spacing: 1.5px;
        }
        .spin-btn:hover:not(:disabled) {
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 12px 40px rgba(255, 215, 0, 0.6);
        }
        .spin-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            filter: grayscale(0.5);
        }
        .result-card {
            margin-top: 22px;
            display: none;
            flex-direction: column;
            align-items: center;
            gap: 12px;
            padding: 18px 26px;
            background: rgba(255, 215, 0, 0.08);
            border: 1px solid rgba(255, 215, 0, 0.3);
            border-radius: 18px;
            backdrop-filter: blur(6px);
            max-width: 95%;
            animation: popIn 0.35s ease;
        }
        .result-card.visible {
            display: flex;
        }
        @keyframes popIn {
            from { opacity: 0; transform: scale(0.92); }
            to { opacity: 1; transform: scale(1); }
        }
        .result-image {
            width: 240px;
            height: 160px;
            object-fit: cover;
            border-radius: 12px;
            border: 3px solid #ffd700;
            box-shadow: 0 6px 20px rgba(0,0,0,0.45);
            display: block;
        }
        .result-fallback {
            font-size: 4rem;
            line-height: 1;
        }
        .result-title {
            font-size: 1.6rem;
            font-weight: 800;
            color: #ffd700;
            text-align: center;
        }
        @media (max-width: 600px) {
            h1 { font-size: 1.4rem; }
            .spin-btn { padding: 12px 32px; font-size: 1rem; }
            .result-image { width: 180px; height: 120px; }
            .result-title { font-size: 1.25rem; }
        }
    </style>
</head>
<body>
    <h1>🎡 Holiday Food Spinning Wheel</h1>
    <p class="subtitle">Spin to discover a traditional Russian New Year dish!</p>

    <div class="wheel-wrapper">
        <div class="pointer"></div>
        <canvas id="wheelCanvas"></canvas>
    </div>

    <button class="spin-btn" id="spinBtn">Spin the Wheel!</button>

    <div class="result-card" id="resultCard">
        <img class="result-image" id="resultImage" alt="">
        <div class="result-fallback" id="resultFallback" style="display:none;"></div>
        <div class="result-title" id="resultTitle"></div>
    </div>

    <script>
        const dishes = [
            { 
                name: "Olivier Salad", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec6d785600a65241c29e1.jpg", 
                emoji: "🥗" 
            },
            { 
                name: "Kholodets", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec88c85600a653849edaf.jpg", 
                emoji: "🍖" 
            },
            { 
                name: "Herring under a Fur Coat", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec74715e9f97df0155e26.jpg", 
                emoji: "🐟" 
            },
            { 
                name: "Blini with Caviar", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec70685600a655d2bbbce.jpg", 
                emoji: "🥞" 
            },
            { 
                name: "Tangerines", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec6c615e9f97de16a0505.jpg", 
                emoji: "🍊" 
            },
            { 
                name: "Crab Salad", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec7c615e9f97dc1220463.jpg", 
                emoji: "🦀" 
            },
            { 
                name: "Champagne", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec88c85600a653849edb2.jpg", 
                emoji: "🥂" 
            },
            { 
                name: "Tartlets with Caviar", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec70685600a655d2bbbce.jpg", 
                emoji: "🥟" 
            },
            { 
                name: "Vinaigrette", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec7c615e9f97dc1220463.jpg", 
                emoji: "🥗" 
            },
            { 
                name: "Pickles", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec76d85600a655c4c280b.jpg", 
                emoji: "🥒" 
            },
            { 
                name: "Pies", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec88c85600a653849edb0.jpg", 
                emoji: "🥟" 
            },
            { 
                name: "Roast Duck with Apples", 
                image: "https://mf.b37mrtl.ru/rbthmedia/images/2017.11/original/5a0ec88c85600a653849edb1.jpg", 
                emoji: "🦆" 
            }
        ];

        const canvas = document.getElementById('wheelCanvas');
        const ctx = canvas.getContext('2d');
        const spinBtn = document.getElementById('spinBtn');
        const resultCard = document.getElementById('resultCard');
        const resultImage = document.getElementById('resultImage');
        const resultFallback = document.getElementById('resultFallback');
        const resultTitle = document.getElementById('resultTitle');

        const SIZE = 700;
        canvas.width = SIZE;
        canvas.height = SIZE;
        const CX = SIZE / 2;
        const CY = SIZE / 2;
        const R = SIZE / 2 - 15;

        const numSlices = dishes.length;
        const sliceAngle = (2 * Math.PI) / numSlices;

        const sliceColors = [
            '#e63946', '#2a9d8f', '#f4a261', '#264653',
            '#e76f51', '#457b9d', '#e9c46a', '#1d3557',
            '#d62828', '#2a9d8f', '#f4a261', '#264653'
        ];

        function splitName(name) {
            const words = name.split(' ');
            const lines = [];
            let current = '';
            words.forEach(word => {
                if ((current + ' ' + word).trim().length > 14) {
                    lines.push(current.trim());
                    current = word;
                } else {
                    current = (current + ' ' + word).trim();
                }
            });
            if (current) lines.push(current);
            return lines;
        }

        function drawWheel(rotation = 0) {
            ctx.clearRect(0, 0, SIZE, SIZE);

            ctx.save();
            ctx.translate(CX, CY);
            ctx.rotate(rotation);
            ctx.translate(-CX, -CY);

            for (let i = 0; i < numSlices; i++) {
                const startAngle = i * sliceAngle;
                const endAngle = startAngle + sliceAngle;

                ctx.beginPath();
                ctx.moveTo(CX, CY);
                ctx.arc(CX, CY, R, startAngle, endAngle);
                ctx.closePath();
                ctx.fillStyle = sliceColors[i % sliceColors.length];
                ctx.fill();
                ctx.strokeStyle = '#ffd700';
                ctx.lineWidth = 2.5;
                ctx.stroke();

                ctx.save();
                ctx.translate(CX, CY);
                ctx.rotate(startAngle + sliceAngle / 2);
                ctx.textAlign = 'right';
                ctx.textBaseline = 'middle';
                ctx.fillStyle = '#ffffff';
                ctx.font = 'bold 17px "Segoe UI", sans-serif';
                ctx.shadowColor = 'rgba(0,0,0,0.75)';
                ctx.shadowBlur = 6;

                const lines = splitName(dishes[i].name);
                const lineHeight = 21;
                const startY = -(lines.length - 1) * lineHeight / 2;

                lines.forEach((line, idx) => {
                    ctx.fillText(line, R - 28, startY + idx * lineHeight);
                });
                ctx.restore();
            }

            ctx.beginPath();
            ctx.arc(CX, CY, R * 0.13, 0, Math.PI * 2);
            ctx.fillStyle = '#0f0f1a';
            ctx.fill();
            ctx.strokeStyle = '#ffd700';
            ctx.lineWidth = 5;
            ctx.stroke();

            ctx.fillStyle = '#ffd700';
            ctx.font = `bold ${R * 0.08}px "Segoe UI", sans-serif`;
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            ctx.shadowColor = 'rgba(255,215,0,0.5)';
            ctx.shadowBlur = 12;
            ctx.fillText('SPIN', CX, CY);

            ctx.restore();
        }

        let currentRotation = 0;
        let isSpinning = false;

        function showResult(dish) {
            resultCard.classList.add('visible');
            resultTitle.textContent = dish.name;

            resultImage.style.display = 'block';
            resultFallback.style.display = 'none';

            resultImage.onload = () => {
                resultImage.style.display = 'block';
                resultFallback.style.display = 'none';
            };
            resultImage.onerror = () => {
                resultImage.style.display = 'none';
                resultFallback.style.display = 'block';
                resultFallback.textContent = dish.emoji;
            };
            resultImage.src = dish.image;
            resultImage.alt = dish.name;
        }

        function spin() {
            if (isSpinning) return;
            isSpinning = true;
            spinBtn.disabled = true;
            resultCard.classList.remove('visible');

            const spinDuration = 4500;
            const spinAngle = 6 * 2 * Math.PI + Math.random() * 2 * Math.PI;
            const startTime = performance.now();
            const startRotation = currentRotation;

            function animate(now) {
                const elapsed = now - startTime;
                const progress = Math.min(elapsed / spinDuration, 1);
                const easeOut = 1 - Math.pow(1 - progress, 3);
                currentRotation = startRotation + spinAngle * easeOut;

                drawWheel(currentRotation);

                if (progress < 1) {
                    requestAnimationFrame(animate);
                } else {
                    const pointerAngle = -Math.PI / 2;
                    let normalizedRot = currentRotation % (2 * Math.PI);
                    if (normalizedRot < 0) normalizedRot += 2 * Math.PI;

                    let adjustedAngle = pointerAngle - normalizedRot;
                    adjustedAngle = ((adjustedAngle % (2 * Math.PI)) + 2 * Math.PI) % (2 * Math.PI);

                    const winningIndex = Math.floor(adjustedAngle / sliceAngle) % numSlices;
                    const winner = dishes[winningIndex];

                    showResult(winner);
                    isSpinning = false;
                    spinBtn.disabled = false;
                }
            }

            requestAnimationFrame(animate);
        }

        drawWheel(0);
        spinBtn.addEventListener('click', spin);
    </script>
</body>
</html>
