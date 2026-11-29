
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HOLINSAXON — A Special Story</title>

<style>
*{
 margin:0;
 padding:0;
 box-sizing:border-box;
}

body{
 background:#080511;
 color:white;
 font-family:Georgia,serif;
 overflow:hidden;
}

#cinema{
 position:fixed;
 inset:0;
 background:
 radial-gradient(ellipse at center,#51204d 0%,#170d28 42%,#05030c 100%);
 overflow:hidden;
}

#stars{
 position:absolute;
 inset:0;
 background-image:
 radial-gradient(2px 2px at 10% 20%,white,transparent),
 radial-gradient(2px 2px at 30% 70%,#ffc8e9,transparent),
 radial-gradient(2px 2px at 70% 25%,white,transparent),
 radial-gradient(2px 2px at 90% 80%,#ffc8e9,transparent),
 radial-gradient(2px 2px at 50% 50%,white,transparent);
 background-size:190px 190px;
 animation:starMove 15s linear infinite,twinkle 3s infinite alternate;
}

@keyframes starMove{
 to{transform:scale(1.3) rotate(8deg)}
}

@keyframes twinkle{
 from{opacity:.3}
 to{opacity:1}
}

.scene{
 position:absolute;
 inset:0;
 display:flex;
 justify-content:center;
 align-items:center;
 flex-direction:column;
 text-align:center;
 padding:20px;
 opacity:0;
 visibility:hidden;
 transition:opacity 1.5s,visibility 1.5s;
}

.scene.active{
 opacity:1;
 visibility:visible;
}

.sceneContent{
 width:min(600px,100%);
}

.smallTitle{
 color:#ffc0df;
 font-size:12px;
 letter-spacing:6px;
 margin-bottom:25px;
}

.mainTitle{
 font-size:clamp(40px,10vw,85px);
 color:#ffe0f0;
 letter-spacing:3px;
 text-shadow:0 0 20px #ff55ad,0 0 60px #bc37d9;
 animation:titleAppear 3s ease both;
}

@keyframes titleAppear{
 from{
  opacity:0;
  transform:translateY(50px) scale(.8);
  filter:blur(15px);
 }
 to{
  opacity:1;
  transform:translateY(0) scale(1);
  filter:blur(0);
 }
}

.subtitle{
 color:#e9d2ed;
 font-size:17px;
 line-height:1.9;
 margin-top:20px;
 animation:fadeUp 2s 1s both;
}

@keyframes fadeUp{
 from{opacity:0;transform:translateY(30px)}
 to{opacity:1;transform:translateY(0)}
}

button{
 padding:14px 30px;
 border:1px solid #ffb6dd;
 border-radius:40px;
 color:white;
 background:linear-gradient(110deg,#e93291,#9236cb);
 box-shadow:0 0 30px #ff55aa66;
 font-size:16px;
 cursor:pointer;
 transition:.4s;
 margin-top:35px;
}

button:hover{
 transform:scale(1.08);
 box-shadow:0 0 50px #ff55aa;
}

/* ATIRGUL SAHNASI */

.roseScene{
 font-size:100px;
 filter:drop-shadow(0 0 30px #ff5db3);
 animation:roseReveal 4s ease both;
}

@keyframes roseReveal{
 0%{opacity:0;transform:scale(.1) rotate(-40deg);filter:blur(15px)}
 60%{opacity:1;transform:scale(1.2) rotate(10deg);filter:blur(0)}
 100%{transform:scale(1) rotate(0)}
}

/* KONVERT */

.envelope{
 width:250px;
 height:160px;
 position:relative;
 margin:55px auto 20px;
 background:linear-gradient(140deg,#ffacd5,#bd337f);
 border-radius:8px;
 box-shadow:0 0 45px #ff4ca7;
 perspective:1000px;
 cursor:pointer;
}

.envBody{
 position:absolute;
 inset:0;
 background:linear-gradient(140deg,#ffacd5,#bd337f);
 clip-path:polygon(0 0,50% 60%,100% 0,100% 100%,0 100%);
 z-index:3;
 border-radius:8px;
}

.envFlap{
 position:absolute;
 inset:0;
 background:#ffd2e7;
 clip-path:polygon(0 0,100% 0,50% 65%);
 transform-origin:top;
 transition:transform 1.5s;
 z-index:4;
}

.envelope.open .envFlap{
 transform:rotateX(180deg);
}

.envHeart{
 position:absolute;
 top:55px;
 left:105px;
 font-size:35px;
 z-index:5;
 transition:.5s;
}

.envelope.open .envHeart{
 opacity:0;
 transform:scale(2);
}

/* MAKTUB */

#letterScene{
 background:rgba(7,3,17,.96);
 backdrop-filter:blur(15px);
 z-index:10;
}

.paper{
 width:min(440px,95%);
 max-height:85vh;
 overflow-y:auto;
 padding:35px 25px;
 border-radius:5px;
 color:#7d2854;
 background:
 linear-gradient(90deg,transparent 30px,#f9d0e1 31px,transparent 32px),
 linear-gradient(#fff9fc,#ffe5ef);
 box-shadow:0 0 50px #ff78c4;
 transform:translateY(120vh) rotate(-10deg) scale(.6);
 transition:transform 1.7s cubic-bezier(.15,.8,.2,1);
}

#letterScene.active .paper{
 transform:translateY(0) rotate(0) scale(1);
}

.paper h2{
 color:#cb317d;
 font-size:30px;
 margin:15px 0 20px;
}

.paper p{
 font-size:17px;
 line-height:1.9;
 margin-bottom:15px;
}

.paperRose{
 font-size:45px;
}

.endText{
 color:#ce3683;
 font-size:20px;
 margin-top:25px;
}

/* KINEMATIK QORA CHEGARALAR */

.cinemaBar{
 position:fixed;
 left:0;
 width:100%;
 height:0;
 background:#000;
 z-index:50;
 transition:height 1.5s;
 pointer-events:none;
}

.cinemaBar.top{top:0}
.cinemaBar.bottom{bottom:0}

body.film .cinemaBar{
 height:7vh;
}

/* ZARRALAR */

.particle{
 position:fixed;
 pointer-events:none;
 z-index:30;
 animation:particleMove 3s ease-out forwards;
}

@keyframes particleMove{
 0%{transform:translate(0,0) scale(.2);opacity:1}
 100%{
  transform:translate(var(--x),var(--y)) scale(1.4) rotate(360deg);
  opacity:0;
 }
}

.fall{
 position:fixed;
 top:-40px;
 pointer-events:none;
 animation:fallDown linear forwards;
 z-index:5;
}

@keyframes fallDown{
 to{transform:translateY(110vh) rotate(720deg);opacity:0}
}

#progress{
 position:fixed;
 top:0;
 left:0;
 width:0;
 height:3px;
 background:#ff8acb;
 z-index:60;
 box-shadow:0 0 15px #ff8acb;
 transition:width 1s;
}

@media(max-width:450px){
 .mainTitle{font-size:42px}
 .paper{padding:25px 18px}
 .paper p{font-size:15px}
}
</style>
</head>

<body>

<div id="cinema">
 <div id="stars"></div>
</div>

<div id="progress"></div>

<div class="cinemaBar top"></div>
<div class="cinemaBar bottom"></div>

<!-- 1-SAHNA -->
<section class="scene active" id="scene1">
 <div class="sceneContent">
  <div class="smallTitle">A MAGICAL STORY</div>
  <h1 class="mainTitle">HOLINSAXON</h1>
  <p class="subtitle">
   Ba'zi insonlar uchun oddiy sovg'a emas,<br>
   alohida bir hikoya yaratiladi...
  </p>
  <button onclick="nextScene(2)">Hikoyani boshlash ✨</button>
 </div>
</section>

<!-- 2-SAHNA -->
<section class="scene" id="scene2">
 <div class="sceneContent">
  <div class="roseScene">🌹</div>
  <h1 class="mainTitle" style="font-size:45px">
   Siz uchun...
  </h1>
  <p class="subtitle">
   Kichik bir atirgul,<br>
   katta bir samimiy tilak.
  </p>
  <button onclick="nextScene(3)">Davom etish 💗</button>
 </div>
</section>

<!-- 3-SAHNA -->
<section class="scene" id="scene3">
 <div class="sceneContent">
  <div class="smallTitle">A SECRET MESSAGE</div>
  <h1 style="font-size:40px;color:#ffd2e9">
   Sizga maktub bor...
  </h1>

  <div class="envelope" id="envelope" onclick="openEnvelope()">
   <div class="envFlap"></div>
   <div class="envHeart">💗</div>
   <div class="envBody"></div>
  </div>

  <p class="subtitle">
   Konvertni bosing va sirli xatni oching.
  </p>
 </div>
</section>

<!-- 4-SAHNA -->
<section class="scene" id="letterScene">
 <div class="paper">
  <div class="paperRose">🌹</div>
  <h2>Aziz Holinsaxon!</h2>

  <p>
   Siz uchun ushbu kichik hikoyani
   tayyorladim.
  </p>

  <p>
   Ba'zan oddiy bir tabassum ham
   kunni yanada go‘zal qiladi.
  </p>

  <p>
   Doimo yuzingizdan tabassum arimasin.
   Orzularingiz amalga oshsin va
   har bir kuningiz quvonchga to‘lsin.
  </p>

  <p>
   Sizga faqat yaxshilik va baxt tilayman!
   💗
  </p>

  <div class="endText">
   Samimiy tilaklar bilan ❤️
  </div>

  <button onclick="finalScene()">Yakuniy syurpriz ✨</button>
 </div>
</section>

<!-- 5-SAHNA -->
<section class="scene" id="scene5">
 <div class="sceneContent">
  <div class="roseScene">💗</div>
  <h1 class="mainTitle">THE END</h1>
  <p class="subtitle">
   Bu kichik hikoya sizga<br>
   tabassum ulashsin! 🌸
  </p>
  <button onclick="restart()">Hikoyani qayta ko‘rish ↻</button>
 </div>
</section>

<script>

/* SAHNALAR */

const scenes=[
 document.getElementById("scene1"),
 document.getElementById("scene2"),
 document.getElementById("scene3"),
 document.getElementById("letterScene"),
 document.getElementById("scene5")
];

let current=0;
let envelopeOpened=false;

function showScene(index){
 scenes.forEach(s=>s.classList.remove("active"));
 scenes[index].classList.add("active");
 current=index;

 document.body.classList.add("film");

 document.getElementById("progress").style.width=
 ((index+1)/scenes.length*100)+"%";

 if(index===3) burst();
}

function nextScene(n){
 showScene(n-1);
}

function openEnvelope(){
 if(envelopeOpened)return;
 envelopeOpened=true;

 document.getElementById("envelope").classList.add("open");

 setTimeout(()=>{
  showScene(3);
 },1300);
}

function finalScene(){
 showScene(4);
 burst();
}

function restart(){
 envelopeOpened=false;
 document.getElementById("envelope").classList.remove("open");
 showScene(0);
}

/* YURAKCHALAR VA YORQIN ZARRALAR */

function burst(){
 const symbols=["💗","💕","✨","🌸","❤️","🌹"];

 for(let i=0;i<65;i++){
  setTimeout(()=>{
   const p=document.createElement("div");
   p.className="particle";
   p.textContent=symbols[Math.floor(Math.random()*symbols.length)];
   p.style.left="50%";
   p.style.top="50%";
   p.style.setProperty("--x",(Math.random()-.5)*innerWidth+"px");
   p.style.setProperty("--y",(Math.random()-.5)*innerHeight+"px");
   p.style.fontSize=(15+Math.random()*22)+"px";

   document.body.appendChild(p);
   setTimeout(()=>p.remove(),3100);
  },i*18);
 }
}

/* GUL BARGI YOMG'IRI */

function falling(){
 const p=document.createElement("div");
 p.className="fall";
 p.textContent=["🌸","🌹","✨","💗"][Math.floor(Math.random()*4)];
 p.style.left=Math.random()*100+"vw";
 p.style.fontSize=(15+Math.random()*18)+"px";
 p.style.animationDuration=(7+Math.random()*6)+"s";

 document.body.appendChild(p);
 setTimeout(()=>p.remove(),14000);
}

setInterval(falling,650);

</script>

</body>
</html>
