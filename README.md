<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>بازی ساعت‌شناسی - کلاس خانم شایسته صفی</title>
    <style>
        body { background: linear-gradient(135deg, #84fab0 0%, #8fd3f4 100%); font-family: Tahoma, sans-serif; text-align: center; padding: 20px; min-height: 100vh; }
        .card { background: white; padding: 25px; border-radius: 30px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); max-width: 450px; margin: auto; }
        canvas { background: #fff; border-radius: 50%; border: 8px solid #333; margin-bottom: 20px; }
        button { background: #ff5e57; color: white; border: none; padding: 15px; border-radius: 15px; font-size: 18px; cursor: pointer; margin: 10px; width: 40%; transition: 0.3s; }
        button:hover { background: #ff3f34; transform: scale(1.1); }
        .hidden { display: none; }
    </style>
</head>
<body>

<audio id="bgMusic" loop><source src="music.mp3" type="audio/mpeg"></audio>

<div id="start-screen" class="card">
    <h1>ساعت رو یاد بگیر! ⏰</h1>
    <p>آموزگار: <strong>شایسته صفی</strong></p>
    <input type="text" id="studentName" placeholder="نام دانش‌آموز قشنگم..." style="padding: 10px; border-radius: 10px; border: 1px solid #ccc; width: 70%;">
    <br><br>
    <button onclick="startGame()" style="width: 80%;">بزن بریم مسابقه! 🚀</button>
</div>

<div id="quiz-screen" class="card hidden">
    <canvas id="clock" width="220" height="220"></canvas>
    <div id="options"></div>
</div>

<div id="result-screen" class="card hidden">
    <h2 id="finalMsg"></h2>
    <div id="cheer" style="font-size: 3em; margin: 20px;"></div>
    <button onclick="location.reload()" style="width: 80%;">بازی دوباره</button>
</div>

<script>
    const canvas = document.getElementById("clock");
    const ctx = canvas.getContext("2d");
    const questions = [
        { h: 3, m: 0, o: ["03:00", "03:15"] }, { h: 6, m: 30, o: ["06:30", "07:30"] },
        { h: 9, m: 15, o: ["09:15", "09:45"] }, { h: 12, m: 0, o: ["12:00", "12:15"] },
        { h: 5, m: 30, o: ["05:30", "04:30"] }, { h: 8, m: 15, o: ["08:15", "08:30"] },
        { h: 2, m: 45, o: ["02:45", "03:45"] }, { h: 10, m: 30, o: ["10:30", "11:30"] },
        { h: 4, m: 15, o: ["04:15", "04:45"] }, { h: 11, m: 0, o: ["11:00", "10:00"] }
    ];

    let currentQ = 0, score = 0;

    function drawClock(h, m) {
        ctx.clearRect(0,0,220,220);
        ctx.strokeStyle = "#333"; ctx.lineWidth = 4;
        ctx.beginPath(); ctx.arc(110,110,100,0,Math.PI*2); ctx.stroke();
        
        // رسم اعداد
        ctx.fillStyle = "#333"; ctx.font = "20px Arial";
        for(let i=1; i<=12; i++){
            let angle = (i-3) * Math.PI/6;
            ctx.fillText(i, 110 + 75*Math.cos(angle)-5, 110 + 75*Math.sin(angle)+7);
        }

        // عقربه ساعت
        let hAngle = (h * 30 + m * 0.5) * Math.PI / 180 - Math.PI/2;
        ctx.lineWidth = 6; ctx.beginPath(); ctx.moveTo(110,110); 
        ctx.lineTo(110+40*Math.cos(hAngle), 110+40*Math.sin(hAngle)); ctx.stroke();
        
        // عقربه دقیقه
        let mAngle = (m * 6) * Math.PI / 180 - Math.PI/2;
        ctx.lineWidth = 3; ctx.beginPath(); ctx.moveTo(110,110); 
        ctx.lineTo(110+70*Math.cos(mAngle), 110+70*Math.sin(mAngle)); ctx.stroke();
    }

    function startGame() {
        document.getElementById("bgMusic").play();
        document.getElementById("start-screen").classList.add("hidden");
        document.getElementById("quiz-screen").classList.remove("hidden");
        showQ();
    }

    function showQ() {
        if(currentQ >= questions.length) return endQuiz();
        let q = questions[currentQ];
        drawClock(q.h, q.m);
        let container = document.getElementById("options");
        container.innerHTML = "";
        q.o.forEach(opt => {
            let btn = document.createElement("button");
            btn.innerText = opt;
            btn.onclick = () => { 
                let correct = q.h.toString().padStart(2,'0')+":"+q.m.toString().padStart(2,'0');
                if(opt === correct) score++; 
                currentQ++; showQ(); 
            };
            container.appendChild(btn);
        });
    }

    function endQuiz() {
        document.getElementById("quiz-screen").classList.add("hidden");
        document.getElementById("result-screen").classList.remove("hidden");
        document.getElementById("finalMsg").innerText = "آفرین! امتیاز نهایی تو: " + score + " از ۱۰";
        document.getElementById("cheer").innerHTML = score >= 8 ? "🏆" : "⭐";
    }
</script>
</body>
</html>
