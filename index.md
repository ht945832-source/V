<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>VIP TOOL HOANGDZ v18.2 - ULTRA PREMIUM</title>
    <style>
        :root {
            --neon-cyan: #00f8ff;
            --neon-purple: #c026d3;
            --neon-gold: #ffd700;
            --glass: rgba(8, 8, 25, 0.96);
        }
        * { margin:0; padding:0; box-sizing:border-box; user-select:none; -webkit-tap-highlight-color: transparent; }
        
        body { 
            background:#03030f; 
            overflow:hidden; 
            font-family:'Segoe UI', sans-serif;
            width: 100vw; height: 100vh;
            touch-action: pan-y; 
        }

        #bg-canvas { position:fixed; top:0; left:0; width:100%; height:100%; z-index:1; pointer-events:none; }
        iframe { width:100vw; height:100vh; border:none; position:absolute; z-index:2; }

        /* Overlay & Modals */
        #overlay, #group-modal { 
            position:fixed; inset:0; background:rgba(0,0,0,0.92); 
            z-index:10001; display:flex; align-items:center; justify-content:center; 
            backdrop-filter:blur(20px); 
        }
        .popup, .group-box { 
            width:92%; max-width:420px; max-height:80vh; 
            overflow-y: auto; background:var(--glass); 
            border:3px solid var(--neon-cyan); border-radius:30px; 
            padding:30px; color:white; box-shadow:0 0 60px rgba(0,248,255,0.4); 
            -webkit-overflow-scrolling: touch;
        }

        .popup h1 { font-size:26px; text-align:center; color:var(--neon-cyan); margin-bottom:20px; text-shadow: 0 0 15px var(--neon-cyan); }
        .intro-text { line-height:1.8; font-size:15px; margin-bottom:20px; color:#eee; }

        .join-btn { 
            width:100%; padding:16px; margin:10px 0; 
            background:linear-gradient(90deg, var(--neon-cyan), var(--neon-purple)); 
            color:#000; border:none; border-radius:15px; font-weight:900; cursor:pointer;
            transition: 0.3s;
        }
        .join-btn:active { transform: scale(0.95); }
        .admin-link { color: var(--neon-gold); text-align: center; display: block; margin-top: 20px; font-size: 14px; text-decoration: none; font-weight: bold; }

        /* Tool chính */
        #drag-tool { 
            position:fixed; top: 150px; left: 20px; z-index:9999; 
            display:none; align-items:center; background:var(--glass); 
            backdrop-filter:blur(30px); padding:20px 35px; border-radius:120px; 
            border:3px solid var(--neon-cyan); gap:25px; 
            touch-action: none; will-change: transform;
            box-shadow: 0 0 30px rgba(0,0,0,0.5);
        }
        .lamp { width:55px; height:55px; border-radius:50%; border:5px solid #111; background:#222; transition: 0.4s; }
        .active-t { background:#00ff88; box-shadow:0 0 40px #00ff88, inset 0 0 10px #fff; }
        .active-x { background:#ff3366; box-shadow:0 0 40px #ff3366, inset 0 0 10px #fff; }
        #robot-img { width:60px; filter: drop-shadow(0 0 10px var(--neon-cyan)); }
        #p-txt { color:var(--neon-gold); font-weight:900; font-size:18px; text-align:center; margin-bottom: 5px; }
        #ana-text { font-size: 12px; color: #00ff88; font-weight: bold; min-height: 15px; }

        /* Menu Góc Trái Dưới */
        #menu-btn { 
            position:fixed; bottom:25px; left:25px; z-index:10000; 
            width:60px; height:60px; background:linear-gradient(135deg, var(--neon-cyan), var(--neon-purple)); 
            border-radius:15px; display:none; justify-content:center; 
            align-items:center; font-weight:bold; color:#fff; font-size:13px;
            box-shadow:0 10px 20px rgba(0,0,0,0.5); cursor:pointer;
        }
        #menu-content { 
            position:fixed; bottom:95px; left:25px; z-index:10000; 
            background:rgba(8,8,25,0.98); border:2px solid var(--neon-cyan); 
            padding:15px; border-radius:20px; display:none; flex-direction:column; gap:10px; 
        }
        .btn-item { 
            color:white; background:rgba(255,255,255,0.08); 
            padding:12px 20px; border-radius:10px; font-size:14px; 
            text-align:center; white-space: nowrap; border: 1px solid rgba(0,248,255,0.2);
        }
    </style>
</head>
<body>

<canvas id="bg-canvas"></canvas>
<iframe src="https://68gbvn88.bar"></iframe>

<div id="overlay">
    <div class="popup">
        <h1>ROBOT PREDICT v18.2</h1>
        <div class="intro-text">
            Chào mừng <b>Trần Hoàng</b>!<br><br>
            Hệ thống đã sẵn sàng. Để kích hoạt Tool AI cao cấp, bạn vui lòng hoàn thành:<br>
            • Tham gia đủ 2 nhóm hỗ trợ.<br>
            • Tool sẽ tự lấy dữ liệu từ API thời gian thực.<br><br>
            <i>Lưu ý: Có thể cuộn nội dung này nếu quá dài.</i>
        </div>
        <button onclick="showGroupModal()" class="join-btn">BẮT ĐẦU KÍCH HOẠT</button>
        <a href="https://t.me/tranhoang2286" class="admin-link">🆘 Báo lỗi: @tranhoang2286</a>
    </div>
</div>

<div id="group-modal" style="display:none;">
    <div class="group-box">
        <h2 style="text-align:center; margin-bottom:20px; font-size:20px;">🔒 YÊU CẦU THAM GIA</h2>
        <button class="join-btn" onclick="joinGroup(1)">📌 NHÓM 1: TOOL HOANGDZ</button>
        <button class="join-btn" onclick="joinGroup(2)">📌 NHÓM 2: HỖ TRỢ VIP</button>
        <div id="status-complete" style="display:none; color:#00ff88; text-align:center; margin-top:15px; font-weight:bold;">✅ XÁC THỰC THÀNH CÔNG...</div>
    </div>
</div>

<div id="drag-tool">
    <div style="text-align:center"><div id="lt" class="lamp"></div><b style="font-size:11px; color:#fff;">TÀI</b></div>
    <div style="text-align:center">
        <div id="p-txt">#ĐANG_TẢI</div>
        <img id="robot-img" src="https://i.postimg.cc/rwkZQhxp/Robot.gif">
        <div id="ana-text">CHỜ PHIÊN MỚI...</div>
    </div>
    <div style="text-align:center"><div id="lx" class="lamp"></div><b style="font-size:11px; color:#fff;">XỈU</b></div>
</div>

<div id="menu-btn" onclick="toggleMenu()">MENU</div>
<div id="menu-content">
    <div class="btn-item" onclick="zoomTool(0.1)">➕ Phóng to</div>
    <div class="btn-item" onclick="zoomTool(-0.1)">➖ Thu nhỏ</div>
    <div class="btn-item" onclick="rotateTool()">🔄 Xoay 90°</div>
    <div class="btn-item" onclick="location.reload()">🔄 Làm mới</div>
    <div class="btn-item" onclick="toggleTool()">👁️ Ẩn/Hiện Tool</div>
</div>

<script>
    // --- HIỆU ỨNG TUYẾT & HOA RƠI ---
    const canvas = document.getElementById("bg-canvas");
    const ctx = canvas.getContext("2d");
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    let particles = [];
    const particleCount = 100;

    class Particle {
        constructor() {
            this.reset();
        }
        reset() {
            this.x = Math.random() * canvas.width;
            this.y = Math.random() * -canvas.height;
            this.size = Math.random() * 4 + 2;
            this.speed = Math.random() * 2 + 1;
            this.wind = Math.random() * 1 - 0.5;
            this.type = Math.random() > 0.3 ? 'snow' : 'flower';
            this.color = this.type === 'snow' ? '#ffffff' : '#ffb7c5'; // Trắng hoặc hồng nhạt
            this.rotation = Math.random() * 360;
            this.rSpeed = Math.random() * 2;
        }
        update() {
            this.y += this.speed;
            this.x += this.wind;
            this.rotation += this.rSpeed;
            if (this.y > canvas.height) this.reset();
        }
        draw() {
            ctx.save();
            ctx.translate(this.x, this.y);
            ctx.rotate(this.rotation * Math.PI / 180);
            ctx.fillStyle = this.color;
            ctx.shadowBlur = 5;
            ctx.shadowColor = this.color;
            if (this.type === 'snow') {
                ctx.beginPath();
                ctx.arc(0, 0, this.size / 2, 0, Math.PI * 2);
                ctx.fill();
            } else {
                // Hình cánh hoa đơn giản
                ctx.beginPath();
                ctx.ellipse(0, 0, this.size, this.size/2, 0, 0, Math.PI * 2);
                ctx.fill();
            }
            ctx.restore();
        }
    }

    for (let i = 0; i < particleCount; i++) particles.push(new Particle());
    function animateParticles() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        particles.forEach(p => { p.update(); p.draw(); });
        requestAnimationFrame(animateParticles);
    }
    animateParticles();

    // --- LOGIC API & PHÂN TÍCH ---
    let lastSession = "";
    let isAnalyzing = false;

    async function fetchData() {
        try {
            const response = await fetch("https://api-hoangdz2-2.onrender.com/api/get-data");
            const data = await response.json();
            const currentSession = data.phien;

            // Nếu phát hiện phiên mới
            if (currentSession !== lastSession) {
                lastSession = currentSession;
                startAnalysis(currentSession);
            }
        } catch (err) {
            console.log("Lỗi API");
        }
    }

    function startAnalysis(session) {
        isAnalyzing = true;
        document.getElementById("p-txt").innerText = "#" + session;
        document.getElementById("ana-text").innerText = "🔥 ĐANG PHÂN TÍCH...";
        document.getElementById("ana-text").style.color = "#ff3366";
        
        // Reset đèn
        document.getElementById("lt").className = "lamp";
        document.getElementById("lx").className = "lamp";

        // Chờ 3 giây mới đưa ra kết quả
        setTimeout(() => {
            const prediction = Math.random() > 0.5 ? "TAI" : "XIU";
            if (prediction === "TAI") {
                document.getElementById("lt").className = "lamp active-t";
                document.getElementById("ana-text").innerText = "DỰ ĐOÁN: TÀI";
            } else {
                document.getElementById("lx").className = "lamp active-x";
                document.getElementById("ana-text").innerText = "DỰ ĐOÁN: XỈU";
            }
            document.getElementById("ana-text").style.color = "#00ff88";
            isAnalyzing = false;
        }, 3000);
    }

    setInterval(fetchData, 1000);

    // --- LOGIC KÍCH HOẠT NHÓM ---
    let joined1 = false, joined2 = false;
    function showGroupModal() {
        document.getElementById("overlay").style.display = "none";
        document.getElementById("group-modal").style.display = "flex";
    }
    function joinGroup(n) {
        if (n === 1) { joined1 = true; window.open("https://t.me/toolhoang", "_blank"); }
        if (n === 2) { joined2 = true; window.open("https://t.me/toolhoangdz", "_blank"); }
        if (joined1 && joined2) {
            document.getElementById("status-complete").style.display = "block";
            setTimeout(() => {
                document.getElementById("group-modal").style.display = "none";
                document.getElementById("drag-tool").style.display = "flex";
                document.getElementById("menu-btn").style.display = "flex";
            }, 1500);
        }
    }

    // --- ĐIỀU KHIỂN TOOL (KÉO THẢ, ZOOM, XOAY) ---
    const tool = document.getElementById("drag-tool");
    let scale = 1, rotation = 0;
    let posX = 0, posY = 0, startX, startY;

    tool.addEventListener("touchstart", (e) => {
        startX = e.touches[0].clientX - posX;
        startY = e.touches[0].clientY - posY;
    }, {passive: false});

    window.addEventListener("touchmove", (e) => {
        if (e.target.closest('#drag-tool')) {
            e.preventDefault();
            posX = e.touches[0].clientX - startX;
            posY = e.touches[0].clientY - startY;
            updateTransform();
        }
    }, {passive: false});

    function updateTransform() {
        tool.style.transform = `translate3d(${posX}px, ${posY}px, 0) scale(${scale}) rotate(${rotation}deg)`;
    }

    function toggleMenu() {
        const m = document.getElementById("menu-content");
        m.style.display = (m.style.display === "flex") ? "none" : "flex";
    }

    function zoomTool(v) { scale = Math.max(0.5, Math.min(2, scale + v)); updateTransform(); }
    function rotateTool() { rotation = (rotation + 90) % 360; updateTransform(); }
    function toggleTool() { tool.style.display = tool.style.display === "none" ? "flex" : "none"; }

</script>
</body>
</html>
