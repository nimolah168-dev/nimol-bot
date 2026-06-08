<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">

    <title>Multi-Chat Delivery Bot Pro</title>

    <script src="https://cdn.tailwindcss.com"></script>

    <link href="https://fonts.googleapis.com/css2?family=Kantumruy+Pro:wght@400;600;700&display=swap" rel="stylesheet">

    <style>
        :root{
            --safe-top: env(safe-area-inset-top);
            --safe-bottom: env(safe-area-inset-bottom);
        }

        *{
            box-sizing:border-box;
        }

        body{
            margin:0;
            width:100vw;
            height:100dvh;
            overflow:hidden;
            background:#000;
            font-family:'Kantumruy Pro',sans-serif;
            -webkit-font-smoothing:antialiased;
        }

        .app-container{
            position:relative;
            width:100%;
            height:100dvh;
            overflow:hidden;
        }

        video{
            position:absolute;
            inset:0;
            width:100%;
            height:100%;
            object-fit:cover;
            background:#000;
        }

        .overlay{
            position:relative;
            z-index:10;
            height:100%;
            display:flex;
            flex-direction:column;
            justify-content:space-between;
            padding:
                calc(var(--safe-top) + 15px)
                15px
                calc(var(--safe-bottom) + 25px)
                15px;
        }

        .glass{
            background:rgba(255,255,255,0.85);
            backdrop-filter:blur(14px);
            -webkit-backdrop-filter:blur(14px);
            border-radius:24px;
            border:1px solid rgba(255,255,255,0.3);
            box-shadow:0 10px 30px rgba(0,0,0,0.2);
        }

        .badge{
            display:flex;
            align-items:center;
            gap:8px;
            width:fit-content;
            padding:10px 16px;
            border-radius:999px;
            color:#fff;
            font-size:13px;
            font-weight:700;
            background:rgba(0,0,0,0.55);
            backdrop-filter:blur(10px);
        }

        .pulse{
            width:10px;
            height:10px;
            border-radius:50%;
            background:#ef4444;
            animation:pulse 1.4s infinite;
        }

        @keyframes pulse{
            0%{transform:scale(0.8);opacity:1;}
            50%{transform:scale(1.4);opacity:0.4;}
            100%{transform:scale(0.8);opacity:1;}
        }

        .capture-btn{
            width:90px;
            height:90px;
            border-radius:50%;
            border:6px solid rgba(255,255,255,0.35);
            background:#fff;
            display:flex;
            align-items:center;
            justify-content:center;
            transition:0.2s;
        }

        .capture-btn:active{
            transform:scale(0.9);
        }

        .capture-btn:disabled{
            opacity:0.4;
        }

        .capture-inner{
            width:62px;
            height:62px;
            border-radius:50%;
            border:4px solid #000;
        }

        .modal{
            position:fixed;
            inset:0;
            z-index:999;
            display:none;
            align-items:center;
            justify-content:center;
            background:rgba(0,0,0,0.75);
            backdrop-filter:blur(10px);
            padding:20px;
        }

        .toast{
            position:fixed;
            top:45%;
            left:50%;
            transform:translate(-50%,-50%);
            z-index:2000;
            display:none;
            max-width:85%;
            padding:18px 26px;
            border-radius:20px;
            background:rgba(0,0,0,0.9);
            color:#fff;
            text-align:center;
            font-weight:700;
            box-shadow:0 20px 40px rgba(0,0,0,0.35);
        }

        input{
            width:100%;
            padding:15px;
            border:none;
            border-radius:18px;
            background:#f1f5f9;
            outline:none;
            font-size:15px;
        }

        button{
            font-family:'Kantumruy Pro',sans-serif;
            cursor:pointer;
        }
    </style>
</head>

<body>

<div class="app-container">

    <!-- បន្ថែម playsinline, autoplay, muted ដើម្បីកុំឱ្យគាំងលើទូរសព្ទ -->
    <video id="webcam" autoplay playsinline muted></video>

    <div class="overlay">

        <!-- TOP -->
        <div class="flex justify-between items-start">

            <div class="space-y-3">

                <div class="badge">
                    <div class="pulse"></div>
                    LIVE HD
                </div>

                <div id="gps-status" class="badge bg-amber-600/70">
                    🛰 កំពុងរក GPS...
                </div>

            </div>

            <button onclick="openSettings()"
                class="glass w-14 h-14 flex items-center justify-center">

                ⚙️

            </button>

        </div>

        <!-- BOTTOM -->
        <div class="space-y-5">

            <div class="glass p-5 flex justify-between items-center text-black">

                <div>
                    <div class="text-[11px] font-bold opacity-50 mb-1">
                        កូអរដោនេ
                    </div>

                    <div id="coords-val" class="font-bold text-lg">
                        --.------, --.------
                    </div>
                </div>

                <div class="text-right">
                    <div class="text-[11px] font-bold opacity-50 mb-1">
                        ម៉ោង
                    </div>

                    <div id="time-val" class="font-bold text-lg">
                        00:00:00
                    </div>
                </div>

            </div>

            <div class="flex flex-col items-center gap-4">

                <button id="btn-snap"
                    class="capture-btn"
                    onclick="processDelivery()"
                    disabled>

                    <div class="capture-inner"></div>

                </button>

                <div id="target-count"
                    class="text-white text-xs font-bold uppercase tracking-widest bg-black/40 px-4 py-2 rounded-full">

                    មិនទាន់កំណត់ CHAT ID

                </div>

            </div>

        </div>

    </div>

</div>

<!-- SETTINGS -->
<div id="settings-modal" class="modal">

    <div class="bg-white rounded-[30px] p-7 w-full max-w-sm">

        <h2 class="text-2xl font-bold mb-6">
            ការកំណត់ BOT
        </h2>

        <div class="space-y-5">

            <div>
                <label class="text-xs font-bold text-slate-400 block mb-2">
                    BOT TOKEN
                </label>

                <input type="password"
                    id="inp-token"
                    placeholder="បញ្ចូល BOT TOKEN">
            </div>

            <div>
                <label class="text-xs font-bold text-slate-400 block mb-2">
                    CHAT IDS
                </label>

                <input type="text"
                    id="inp-ids"
                    placeholder="-100123456, 123456">
            </div>

        </div>

        <div class="space-y-3 mt-7">

            <button onclick="saveAndClose()"
                class="w-full bg-blue-600 text-white p-4 rounded-2xl font-bold">

                រក្សាទុក

            </button>

            <button onclick="closeSettings()"
                class="w-full bg-slate-100 p-4 rounded-2xl font-bold text-slate-500">

                បិទ

            </button>

            <button onclick="clearAllData()"
                class="w-full text-red-500 text-xs font-bold pt-2">

                លុបទិន្នន័យទាំងអស់

            </button>

        </div>

    </div>

</div>

<!-- LOADING -->
<div id="loader" class="modal">

    <div class="flex flex-col items-center">

        <div class="w-14 h-14 border-4 border-white/20 border-t-white rounded-full animate-spin mb-4"></div>

        <div class="text-white font-bold">
            កំពុងផ្ញើ...
        </div>

    </div>

</div>

<!-- TOAST -->
<div id="toast" class="toast"></div>

<canvas id="canvas" hidden></canvas>

<script>
    const video = document.getElementById('webcam');
    const canvas = document.getElementById('canvas');

    const btnSnap = document.getElementById('btn-snap');

    const gpsStatus = document.getElementById('gps-status');
    const coordsVal = document.getElementById('coords-val');
    const timeVal = document.getElementById('time-val');

    const toast = document.getElementById('toast');
    const loader = document.getElementById('loader');

    let currentGeo = null;
    let localStream = null;

    // TOAST
    function showToast(msg, duration = 3000){

        toast.textContent = msg;

        toast.style.display = 'block';

        setTimeout(() => {
            toast.style.display = 'none';
        }, duration);
    }

    // CAMERA (កែសម្រួលដើម្បីឱ្យដំណើរការបានរលូនលើទូរសព្ទគ្រប់ប្រភេទ)
    async function initCamera(){
        // បិទកាមេរ៉ាចាស់សិន បើមានដំណើរការ
        if(localStream){
            localStream.getTracks().forEach(track => track.stop());
        }

        try{
            const constraints = {
                video: {
                    facingMode: 'environment', // ប្រើកាមេរ៉ាក្រោយ
                    width: { ideal: 1280 },
                    height: { ideal: 720 }
                },
                audio: false
            };

            const stream = await navigator.mediaDevices.getUserMedia(constraints);
            localStream = stream;
            video.srcObject = stream;
            
            // ធានាថាកាមេរ៉ានឹង Play ពិតប្រាកដ
            await video.play();

        }catch(err){
            console.error("Camera Error: ", err);
            showToast("សូមអនុញ្ញាតបើកប្រើប្រាស់ Camera ក្នុង Setting ទូរសព្ទរបស់អ្នក");
        }
    }

    // GPS
    function initGPS(){

        navigator.geolocation.watchPosition(

            (pos)=>{

                currentGeo = pos.coords;

                coordsVal.textContent =
                    `${pos.coords.latitude.toFixed(6)}, ${pos.coords.longitude.toFixed(6)}`;

                gpsStatus.textContent = "✅ GPS ដំណើរការល្អ";

                gpsStatus.className = "badge bg-green-600/70";

                btnSnap.disabled = false;

            },

            ()=>{

                gpsStatus.textContent = "❌ GPS មានបញ្ហា";

                gpsStatus.className = "badge bg-red-600/70";

                btnSnap.disabled = true;

            },

            {
                enableHighAccuracy:true,
                maximumAge:0,
                timeout:10000
            }
        );
    }

    // CLOCK
    setInterval(()=>{

        timeVal.textContent =
            new Date().toLocaleTimeString('km-KH',{
                hour12:false
            });

    },1000);

    // SEND PHOTO
    async function processDelivery(){

        const token = localStorage.getItem('DB_TOKEN');
        const rawIds = localStorage.getItem('DB_IDS');

        if(!token || !rawIds){

            showToast("សូមកំណត់ TOKEN និង CHAT ID");

            openSettings();

            return;
        }

        if(!currentGeo){

            showToast("GPS មិនទាន់រួចរាល់");

            return;
        }

        loader.style.display = 'flex';

        // យកទំហំពិតប្រាកដចេញពីវីដេអូដែលកំពុងដំណើរការ
        canvas.width = video.videoWidth || 1280;
        canvas.height = video.videoHeight || 720;

        const ctx = canvas.getContext('2d');

        ctx.drawImage(video,0,0, canvas.width, canvas.height);

        canvas.toBlob(async(blob)=>{

            const ids = rawIds
                .split(',')
                .map(x => x.trim())
                .filter(x => x !== "");

            let success = 0;

            const now = new Date();

            const dateStr =
                now.toLocaleDateString('km-KH');

            const timeStr =
                now.toLocaleTimeString('km-KH',{
                    hour12:false
                });

            let caption =
`📡 របាយការណ៍ដឹកជញ្ជូនថ្មី
━━━━━━━━━━━━━━━

🕒 ម៉ោង៖ ${dateStr} ${timeStr}

📍 ទីតាំងផែនទី
https://www.google.com/maps?q=${currentGeo.latitude},${currentGeo.longitude}

🛰 កូអរដោនេ៖
${currentGeo.latitude}, ${currentGeo.longitude}

━━━━━━━━━━━━━━━`;

            for(const chatId of ids){

                const fd = new FormData();

                fd.append('chat_id', chatId);
                fd.append('photo', blob, 'delivery.jpg');
                fd.append('caption', caption);

                try{

                    const res = await fetch(
                        `https://api.telegram.org/bot${token}/sendPhoto`,
                        {
                            method:'POST',
                            body:fd
                        }
                    );

                    const data = await res.json();

                    if(data.ok){
                        success++;
                    }

                }catch(e){

                    console.log(e);

                }
            }

            loader.style.display = 'none';

            showToast(
                `បានផ្ញើជោគជ័យ ${success}/${ids.length}`
            );

        },'image/jpeg',0.92);
    }

    // SETTINGS
    function openSettings(){

        document.getElementById('inp-token').value =
            localStorage.getItem('DB_TOKEN') || '';

        document.getElementById('inp-ids').value =
            localStorage.getItem('DB_IDS') || '';

        document.getElementById('settings-modal').style.display = 'flex';
    }

    function closeSettings(){

        document.getElementById('settings-modal').style.display = 'none';
    }

    // រក្សាទុកទិន្នន័យ
    function saveAndClose(){

        const token =
            document.getElementById('inp-token').value.trim();

        const ids =
            document.getElementById('inp-ids').value.trim();

        if(!token || !ids){

            showToast("សូមបំពេញឲ្យគ្រប់");

            return;
        }

        localStorage.setItem('DB_TOKEN', token);
        localStorage.setItem('DB_IDS', ids);

        updateTargetUI();

        closeSettings();

        showToast("រក្សាទុកជោគជ័យ");
    }

    function updateTargetUI(){

        const ids = localStorage.getItem('DB_IDS');

        if(ids){

            const count =
                ids.split(',')
                .filter(x => x.trim() !== "")
                .length;

            document.getElementById('target-count').textContent =
                `ភ្ជាប់រួច៖ ${count} CHAT IDS`;
        }
    }

    function clearAllData(){

        if(confirm("លុបទិន្នន័យទាំងអស់?")){

            localStorage.clear();

            location.reload();
        }
    }

    // បើកដំណើរការកាមេរ៉ាឡើងវិញពេលត្រឡប់មកកាន់ Tab កម្មវិធីវិញ (ការពារការគាំងខ្មៅ)
    document.addEventListener('visibilitychange', () => {
        if (document.visibilityState === 'visible') {
            initCamera();
        }
    });

    // START
    window.onload = ()=>{

        initCamera();

        initGPS();

        updateTargetUI();
    };
</script>

</body>
</html>
<back 🔙 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
