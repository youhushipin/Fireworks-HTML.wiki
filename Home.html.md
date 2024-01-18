<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fireworks Effect</title>
    <style>
        body {
            margin: 0;
            overflow: hidden;
        }

        canvas {
            display: block;
        }
    </style>
</head>
<body>
    <canvas id="fireworksCanvas"></canvas>

    <script>
        // JavaScript代码用于创建烟花效果
        const canvas = document.getElementById('fireworksCanvas');
        const ctx = canvas.getContext('2d');

        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        const fireworks = [];

        function Firework() {
            this.x = Math.random() * canvas.width;
            this.y = canvas.height;
            this.color = getRandomColor();
            this.radius = 5;
            this.velocity = {
                x: Math.random() * 5 - 2.5,
                y: -Math.random() * 5 - 5
            };
            this.gravity = 0.2;
        }

        function getRandomColor() {
            const letters = '0123456789ABCDEF';
            let color = '#';
            for (let i = 0; i < 6; i++) {
                color += letters[Math.floor(Math.random() * 16)];
            }
            return color;
        }

        Firework.prototype.draw = function () {
            ctx.beginPath();
            ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2, false);
            ctx.fillStyle = this.color;
            ctx.fill();
        };

        Firework.prototype.update = function () {
            this.draw();
            this.velocity.y += this.gravity;
            this.x += this.velocity.x;
            this.y += this.velocity.y;

            if (this.y <= 0) {
                fireworks.splice(fireworks.indexOf(this), 1);
            }
        };

        function createFirework() {
            const firework = new Firework();
            fireworks.push(firework);
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            if (Math.random() < 0.03) {
                createFirework();
            }

            for (let i = 0; i < fireworks.length; i++) {
                fireworks[i].update();
            }

            requestAnimationFrame(animate);
        }

        animate();
    </script>
</body>
</html>
