<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مسابقه ساعت‌شناسی - خانم شایسته صفی</title>
    <style>
        body { 
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 99%, #fad0c4 100%); 
            font-family: 'Tahoma', sans-serif; 
            text-align: center; 
            margin: 0; 
            padding: 20px; 
            min-height: 100vh; 
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .card { 
            background: rgba(255, 255, 255, 0.95); 
            padding: 30px; 
            border-radius: 40px; 
            box-shadow: 0 15px 35px rgba(0,0,0,0.2); 
            max-width: 400px; 
            width: 90%;
            border: 5px solid #fff;
        }
        canvas { 
            filter: drop-shadow(0 5px 15px rgba(0,0,0,0.2));
            margin-bottom: 10px;
        }
        h1 { color: #ff5e57; font-size: 28px; margin-bottom: 10px; }
        p { color: #555; font-size: 18px; }
        
        input[type="text"] {
            padding: 15px; 
            border-radius: 15px; 
            border: 2px solid #ff9a9e; 
            width: 80%; 
            font-size: 18px; 
            text-align: center;
            margin-bottom: 20px;
        }

        .btn-container {
            display: flex;
            flex-direction: column;
            gap: 15px;
            align-items: center;
        }

        button { 
            background: #4facfe; 
            color: white; 
            border: none; 
            padding: 15px 20px; 
            border-radius: 20px; 
            font-size: 22px; 
            font-weight: bold;
            cursor: pointer; 
            width: 100%; 
            transition: all 0.2s ease;
            box-shadow: 0 4px 15px rgba(79, 172, 254, 0.4);
        }
        button:hover { transform: scale(1.05); background: #00f2fe; }
        button:active { transform: scale(0.95); }

        .option-btn { background: #ff7e5f; box-shadow: 0 4px 15px rgba(255, 126, 95, 0.4); }
        .option-btn:hover { background: #feb47b; }

        .hidden { display: none; }
        .teacher-name { color: #ff5e57; font-weight: bold; }
    </style>
</head>
<body>

<!-- فایل صوتی را در کنار این فایل قرار دهید -->
<audio id="bgMusic" loop><source src="music.mp3" type="audio/mpeg"></audio>

<!-- صفحه شروع -->
<div id="start-screen" class="card">
    <h1>⏰ مسابقه ساعت‌شناسی</h1>
    <p>آموزگار : <span class="teacher-name">شایسته صفی</span></p>
    <input type="text" id="studentName" placeholder="اسم قهرمان رو بنویس...">
    <button onclick="startGame()">شروع بازی هیجان‌انگیز! 🚀</button>
</div>

<!-- صفحه سوالات -->
<div id="quiz-screen" class="card hidden">
    <canvas id="clock" width="260" height="260"></canvas>
    <div id="options" class="btn-container"></div>
</div>

<!-- صفحه نتیجه -->
<div id="result-screen" class="card hidden">
    <h2 id="finalMsg"></h2>
    <div id="cheer" style="font-size: 4em; margin: 20px;"></div>
    <button onclick="location.reload()">دوباره امتحان کن 🔄</button>
</div>

<script>
    const canvas = document.getElementById("clock");
    const ctx = canvas.getContext("2d");
    
    // سوالات متنوع (ساعت کامل، نیم‌ساعت، ربع‌ساعت)
    const questions = [
        { h: 3, m: 0, o: ["03:00", "03:15"] },
        { h: 6, m: 30, o: ["06:00", "06:30"] },
        { h: 9, m: 15, o: ["09:15", "09:45"] },
        { h: 1, m: 0, o: ["01:00", "01:30"] },
        { h: 12, m: 30, o: ["12:30", "12:00"] },
        { h: 4, m: 45, o: ["04:45", "04:15"] },
        { h: 8, m: 15, o: ["08:15", "08:00"] },
        { h: 10, m: 30, o: ["10:30", "11:30"] },
        { h: 5, m: 0, o: ["05:00", "05:15"] },
        { h: 7, m: 45, o: ["07:45", "07:30"] }
    ];

    let currentQ = 0, score = 0;

    function drawClock(h, m) {
        const cx = 130, cy = 130, r = 110;
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // ۱. رسم بدنه ساعت (سایه و قاب)
        ctx.beginPath();
        ctx.arc(cx, cy, r + 5, 0, Math.PI * 2);
        ctx.fillStyle = "#333"; // حاشیه تیره
        ctx.fill();

        ctx.beginPath();
        ctx.arc(cx, cy, r, 0, Math.PI * 2);
        ctx.fillStyle = "white"; // صفحه ساعت
        ctx.fill();
        ctx.strokeStyle = "#4facfe";
        ctx.lineWidth = 8;
        ctx.stroke();

        // ۲. رسم نقاط دقیقه‌ (Ticks)
        ctx.strokeStyle = "#ddd";
        ctx.lineWidth = 2;
        for (let i = 0; i < 60; i++) {
            let angle = (i * 6) * Math.PI / 180;
            let len = i % 5 === 0 ? 15 : 7;
            ctx.beginPath();
            ctx.moveTo(cx + Math.cos(angle) * (r - 5), cy + Math.sin(angle) * (r - 5));
            ctx.lineTo(cx + Math.cos(angle) * (r - 5 - len), cy + Math.sin(angle) * (r - 5 - len));
            ctx.stroke();
        }

        // ۳. رسم اعداد (بسیار بزرگ و خوانا)
        ctx.fillStyle = "#333";
        ctx.font = "bold 24px Tahoma";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        for (let i = 1; i <= 12; i++) {
            let angle = (i * 30 - 90) * Math.PI / 180;
            let x = cx + Math.cos(angle) * (r - 30);
            let y = cy + Math.sin(angle) * (r - 30);
            ctx.fillText
