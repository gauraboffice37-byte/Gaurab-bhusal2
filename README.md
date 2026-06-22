🎮 1. Game Concept (तिमीले भनेजस्तै)

तिमीको game यस्तो हुन्छ:

🚌 नेपाली Bus (Province अनुसार route)
👨‍✈️ Driver control
🌧️ Wiper system
🛑 Brake + Accelerator
🛣️ Road driving
📱 Mobile + 💻 PC मा चल्ने
📥 Download गर्न मिल्ने
📢 Ads देखिने (Google AdMob / AdSense)
🧠 2. कुन Software प्रयोग गर्ने ?

Game बनाउनका लागि:

👉 Beginner का लागि BEST:

Unity (C#) → Mobile + PC दुबै चल्छ
Alternative: HTML + JavaScript (Web Game)

👉 तिमी जस्तो beginner को लागि:
➡️ सुरुमा HTML/JS Game बनाउँछौ (easy)
➡️ पछि Unity मा upgrade

🧾 3. Simple Bus Game (Demo Code)

यो basic web game हो (start गर्न)

👉 Notepad मा save गर: bus-game.html

👉 Open गर्दा:

⬆️ = accelerator
⬇️ = brake
⬅️➡️ = steering
🌧️ 4. Wiper + Driver Add Idea

तिमी future मा add गर्न सक्छौ:

Rain effect (JS animation)
Wiper (line animation)
Driver image (PNG)
💰 5. Ads राखेर पैसा कमाउने
Option 1: Web Game

👉 Website मा राखेर:

Google AdSense use गर

👉 Apply here:
👉 https://www.google.com/adsense

Option 2: Mobile Game (BEST 💸)

👉 Unity मा बनाउनु अनि:

Google AdMob use गर

👉 https://admob.google.com

📢 Ads types:

Banner Ads
Reward Ads
Interstitial Ads
📥 6. Downloadable Game बनाउने

👉 2 तरिका:

🌐 Web Game
GitHub Pages मा upload गर
APK बनाउन PWA convert
📱 Mobile App
Unity → APK export
Play Store मा upload

👉 Play Store:
https://play.google.com/console

🇳🇵 7. Nepali Bus Features (Advanced Idea)

तिमी add गर्न सक्छौ:

🗺️ Province route:
Province 1 → Terai road
Gandaki → Hill road
Karnali → off-road
🚌 Nepali Bus name:
“Gaurab Yatayat”
“Manungkot Deluxe”
🎵 Nepali music background
🚀 8. Important Reality (साँचो कुरा)

👉 Game बाट पैसा कमाउन:

Users चाहिन्छ (1000+)
Ads click/views चाहिन्छ
Time लाग्छ (1–3 months minimum)
🧭 9. Next Step (म तिमीलाई help गर्छु)

यदि तिमी serious छौ भने म:

✅ 
Full Unity Project structure
✅ 
AdMob integration
✅ 
APK publish guide
✅ 
YouTube channel मा promote गर्ने तरीका

सब step-by-step बनाइदिन्छु 👍

👉 अब मलाई भन:
“Unity मा बनाउने हो कि Website game नै upgrade गर्ने ?”

website

ठिक छ Gaurab 👍 अब हामी Website Bus Game (Ads सहित पैसा कमाउने) लाई upgrade गर्छौँ — step-by-step, practical तरिकाले 💻🚌💰

🌐 1. तिम्रो Game Website Structure

तिमीले यस्तो structure बनाउ:

bus-game/
│── index.html
│── style.css
│── game.js
│── ads.txt
│── images/
│     └── bus.png
🎮 2. Advanced Bus Game (Upgrade Version)

👉 यो code copy गरेर index.html मा राख

🎨 style.css
body {
  text-align: center;
  background: skyblue;
  font-family: Arial;
}

canvas {
  background: gray;
}

.ads {
  background: white;
  padding: 10px;
  margin: 10px;
}
🧠 game.js
let canvas = document.getElementById("game");
let ctx = canvas.getContext("2d");

let bus = { x: 180, y: 400, speed: 0 };
let rain = false;

document.addEventListener("keydown", function(e){
    if(e.key == "ArrowUp") bus.speed += 1;
    if(e.key == "ArrowDown") bus.speed -= 1;
    if(e.key == "ArrowLeft") bus.x -= 10;
    if(e.key == "ArrowRight") bus.x += 10;
});

function rainToggle(){
    rain = !rain;
}

function drawBus(){
    ctx.fillStyle = "yellow";
    ctx.fillRect(bus.x, bus.y, 40, 80);

    // Driver
    ctx.fillStyle = "black";
    ctx.fillRect(bus.x+10, bus.y+10, 10, 10);
}

function drawRain(){
    if(rain){
        ctx.fillStyle = "blue";
        for(let i=0;i<50;i++){
            ctx.fillRect(Math.random()*400, Math.random()*500, 2, 10);
        }

        // Wiper
        ctx.strokeStyle = "black";
        ctx.beginPath();
        ctx.moveTo(150, 450);
        ctx.lineTo(250, 350);
        ctx.stroke();
    }
}

function gameLoop(){
    ctx.clearRect(0,0,400,500);

    bus.y -= bus.speed;

    drawBus();
    drawRain();

    requestAnimationFrame(gameLoop);
}

gameLoop();
📢 3. Google Ads (Money System 💰)
🔹 Step 1: AdSense Account बनाउ

👉 https://www.google.com/adsense

🔹 Step 2: Approval पाएपछि code हाल

👉 Banner राख्न:

<ins class="adsbygoogle"
     style="display:block"
     data-ad-client="ca-pub-XXXXXXXX"
     data-ad-slot="1234567890"></ins>
📥 4. Website Upload (FREE 🔥)
GitHub Pages प्रयोग गर:

👉 https://github.com

Steps:
Account बनाउ
New repository → bus-game
Code upload
Settings → Pages → Enable

👉 तिम्रो website:

https://gaurabbhusal.github.io/bus-game
📱 5. Mobile मा App जस्तै बनाउने

👉 PWA (Progressive Web App) बनाउ

Add:

<link rel="manifest" href="manifest.json">

👉 यसले:

Install button आउँछ
App जस्तो देखिन्छ
🇳🇵 6. Nepali Features Add Ideas

तिमी future मा add गर्न सक्छौ:

🗺️ Map (Province 1–7)
🚌 Real Nepali Bus image
🎵 Nepali song
🚧 Traffic system
🏁 Level system
💸 7. पैसा कमाउने Reality

👉 कमाउनका लागि:

1000+ visitors/day
SEO + YouTube promotion
Regular update
🚀 8. Next Upgrade (म तिमीलाई बनाइदिन्छु)

तिमी चाह्यौ भने म:

✅ Full professional UI
✅ Real bus image
✅ Score system
✅ Traffic + accident system
✅ APK converter (Play Store upload)
