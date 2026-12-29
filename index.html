from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json, re, threading, time, webbrowser
from urllib.parse import urlparse

HOST, PORT = "0.0.0.0", 8000
CHAT_LOCK = threading.Lock()
CHAT_LOG = [{"user": "TamilNaduGame", "text": "Welcome! No 10-digit numbers or bad words.", "ts": time.time()}]
BAD_WORDS = re.compile(r"\b(fuck|shit|bitch|asshole|bastard|idiot|fool|punda|oombu|baadu)\b", re.I)
TEN_DIGIT = re.compile(r"(?<!\d)\d{10}(?!\d)")

def sanitize_message(user: str, text: str):
    clean_user = re.sub(r"[^A-Za-z0-9_ -]", "", (user or "Viewer")).strip()[:18] or "Viewer"
    clean_text = (text or "").strip()[:180]
    if not clean_text:
        return None, "Empty message"
    if TEN_DIGIT.search(re.sub(r"\D", "", clean_text)) or TEN_DIGIT.search(clean_text):
        return None, "10-digit numbers are blocked"
    if BAD_WORDS.search(clean_text):
        return None, "Bad words are blocked"
    return {"user": clean_user, "text": clean_text, "ts": time.time()}, None

PAGE = r"""<!doctype html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>ALLWIN NEON CITY • TAMIL NADU GAME</title><style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#091526;color:#eef8ff;font-family:Arial,sans-serif}
#hud{position:fixed;inset:12px;pointer-events:none;z-index:5;display:none;justify-content:space-between;align-items:flex-start;gap:12px}
.b{font-weight:900;letter-spacing:2px;font-size:18px;text-shadow:0 0 14px #ff7b54}.b span{color:#ff39d4}
#mission{margin-top:8px;background:#071525e0;border-left:3px solid #ff39d4;padding:6px 10px;border-radius:4px;font-size:12px;max-width:490px}
.btnRow{margin-top:8px;display:flex;gap:6px;pointer-events:auto;flex-wrap:wrap}
.hudBtn{background:#0b2538;border:1px solid #22d3ee;color:#e0f2fe;padding:5px 10px;border-radius:6px;font-size:11px;font-weight:700;cursor:pointer}
.hudBtn.bus{border-color:#eab308;color:#fef08a}.hudBtn.tp{border-color:#f43f5e;color:#fecdd3}
.s{display:flex;gap:6px;flex-wrap:wrap;justify-content:flex-end;max-width:720px;pointer-events:auto}
.s>*{background:#071525e6;border:1px solid #1e7891;border-radius:7px;padding:6px 9px;font-size:11px}
#travelBox{position:fixed;right:12px;top:78px;z-index:12;display:none;flex-direction:column;gap:5px;background:#061322f5;border:1px solid #38bdf8;border-radius:10px;padding:8px;min-width:210px}
#travelBox button{background:#0f2942;border:1px solid #22d3ee;color:#fff;padding:6px 10px;border-radius:6px;font-size:11px;font-weight:700;cursor:pointer;text-align:left}
#windshield{position:fixed;inset:0;border:14px solid rgba(15,23,42,.72);border-bottom:124px solid rgba(9,13,22,.92);box-shadow:inset 0 0 60px rgba(0,0,0,.65);pointer-events:none;z-index:4;display:none}
#carScreen{position:fixed;left:50%;bottom:126px;transform:translateX(-50%);width:270px;height:72px;background:#040b14e8;border:2px solid #38bdf8;border-radius:10px;display:none;z-index:7;pointer-events:none;padding:6px 10px;font-size:11px}
#dash{position:fixed;left:50%;bottom:44px;transform:translateX(-50%);display:none;gap:8px;align-items:center;flex-wrap:wrap;justify-content:center;background:#06111df0;border:1px solid #22d3ee;border-radius:10px;padding:6px 12px;font-size:12px;z-index:7;pointer-events:none}
#rpmDial{width:64px;height:64px}
.pill{padding:3px 8px;border-radius:5px;background:#0f172a;border:1px solid #334155}.on{background:#16a34a;color:#fff;border-color:#4ade80}.warn{background:#b45309;color:#fff;border-color:#fbbf24}
#killCam{position:fixed;inset:0;pointer-events:none;z-index:12;display:none;border:6px solid rgba(255,45,85,.75);box-shadow:inset 0 0 90px rgba(255,20,60,.45)}
#killCamTag{position:fixed;left:50%;top:11%;transform:translateX(-50%);background:#1a0610e8;border:1px solid #ff3b5c;color:#ffd6de;padding:6px 16px;border-radius:999px;font-weight:800;letter-spacing:2px;font-size:12px}
#chatPanel{position:fixed;left:12px;bottom:48px;width:270px;background:#061220e6;border:1px solid #1e7891;border-radius:10px;padding:8px;z-index:9;display:none;font-size:11px}
#chatLog{height:88px;overflow-y:auto;display:flex;flex-direction:column;gap:4px;margin-bottom:6px}
#chatForm{display:flex;gap:4px}#chatName{width:68px}#chatInput{flex:1}
#chatForm input{background:#0b1f33;border:1px solid #2b6cb0;color:#fff;border-radius:5px;padding:4px 6px;font-size:11px}
#chatForm button{background:#0284c7;border:0;color:#fff;border-radius:5px;padding:4px 8px;font-weight:700;cursor:pointer}
#toast{position:fixed;left:50%;top:18%;transform:translateX(-50%);background:#06111eee;border:1px solid #ff39d4;border-radius:8px;padding:10px 16px;display:none;z-index:9}
#minimap{position:fixed;right:12px;bottom:46px;width:166px;height:166px;border-radius:12px;border:1px solid #1e7891;background:#06111de8;z-index:6;pointer-events:none;display:none}
#bar{position:fixed;bottom:10px;left:50%;transform:translateX(-50%);background:#06111ddd;border:1px solid #216179;border-radius:8px;padding:7px 12px;font-size:11px;white-space:nowrap;z-index:6;display:none}
#xhair{position:fixed;left:50%;top:50%;width:12px;height:12px;margin:-6px 0 0 -6px;border:1.5px solid #fff;border-radius:50%;pointer-events:none;z-index:7;opacity:.8;display:none}
#overlay{position:fixed;inset:0;display:grid;place-items:center;background:radial-gradient(circle at 70% 25%,rgba(255,115,90,.36),rgba(10,18,38,.92) 55%,rgba(2,5,13,.98));z-index:20;text-align:center}
#overlay.end{background:rgba(165,10,20,.72)}
.box{width:min(620px,92vw);padding:28px;background:#071322eb;border:1px solid rgba(255,130,110,.55);border-radius:18px}
.box button{margin:8px 4px 0;background:linear-gradient(90deg,#ff5e62,#ff9966);border:0;color:#fff;padding:11px 22px;border-radius:9px;font-weight:700;cursor:pointer}
</style></head><body>
<div id="windshield"></div>
<div id="killCam"><div id="killCamTag">TARGET ELIMINATED • KILL CAM</div></div>
<div id="hud">
 <div>
  <div class="b">ALLWIN <span>NEON CITY</span></div>
  <div id="mission">Loading...</div>
  <div class="btnRow">
   <button class="hudBtn bus" id="btnBusAuto">TN ARASU AUTOPILOT</button>
   <button class="hudBtn" id="btnCam">CAM (V)</button>
   <button class="hudBtn" id="btnDash">INTERIOR (I)</button>
   <button class="hudBtn" id="btnLights">LIGHTS (L)</button>
   <button class="hudBtn" id="btnBoat">BOAT → SL (8km)</button>
  </div>
 </div>
 <div class="s">
  <b id="cash">₹ 25,000</b><span id="hp">HP 100</span><span id="wep">PISTOL</span><span id="ammo">12/96</span>
  <span id="wanted">☆☆☆☆☆</span><span id="veh">ON FOOT</span><span id="spd">0 km/h</span><span id="dmg">0%</span>
  <button class="hudBtn tp" id="btnTravel">TRAVEL ▾</button>
 </div>
</div>
<div id="travelBox">
 <button data-tp="0,14,0">Chennai Hub</button>
 <button data-tp="-620,420,0">Madurai (Gopuram)</button>
 <button data-tp="-980,-120,0">Erode (Collector &amp; Sign)</button>
 <button data-tp="140,1120,0">Rameswaram Jetty</button>
 <button data-tp="140,2260,1">Sri Lanka (8 km Sea)</button>
 <button data-tp="-1180,-860,0">Mumbai Seafront</button>
 <button data-tp="1080,-260,0">Airport Bus Stop &amp; Jets</button>
 <button data-tp="-820,-640,0">Military Base</button>
</div>
<div id="carScreen">
 <div style="display:flex;justify-content:space-between;color:#7dd3fc;font-weight:700"><span>V8 INFOTAINMENT</span><span id="csZone">CHENNAI</span></div>
 <div id="csRoute" style="margin-top:4px;color:#e2e8f0">Bus: Chennai → Madurai → Erode → Airport → Rameswaram</div>
 <div id="csTele" style="margin-top:4px;color:#34d399">Gear 1 • Max 150 km/h</div>
</div>
<div id="dash">
 <canvas id="rpmDial" width="64" height="64"></canvas>
 <span id="dGear" class="pill">G1</span><span id="dRpm" class="pill">RPM 900</span><span id="dSpd" class="pill">0 KM/H</span>
 <span id="dGas" class="pill">GAS</span><span id="dBrk" class="pill">BRAKE</span>
 <span id="dAlt" class="pill" style="display:none">ALT 0m</span>
</div>
<div id="chatPanel">
 <div style="font-weight:700;color:#7dd3fc;margin-bottom:4px">TAMIL NADU GAME LIVE CHAT</div>
 <div id="chatLog"></div>
 <form id="chatForm"><input id="chatName" placeholder="Name" value="Viewer"><input id="chatInput" placeholder="Message (no 10-digit/slurs)"><button>Send</button></form>
</div>
<div id="xhair"></div><div id="toast"></div>
<canvas id="minimap" width="166" height="166"></canvas>
<div id="bar">WASD Move/Drive • [ / ] Gears (1–9, R) • Q Weapon • LMB Laser • E Door/Board • Plane: W/S Thrust, Space/Shift Pitch • TRAVEL Top-Right</div>
<div id="overlay"><div class="box" id="startBox"><h1>ALLWIN <span>NEON CITY</span></h1><p>Solid collision (no glitching), hinged door entry, TVK அரசு &amp; CM Vijay bus livery, Erode Collector Office + I ❤️ Erode, Rameswaram boats + Sri Lanka (8 km), 150 km/h V8 physics &amp; live chat.</p><button id="go">ENTER WORLD</button></div>
<div class="box" id="endBox" style="display:none"><h1 id="endTitle">WASTED</h1><p id="endSub"></p><button id="respawn">RESPAWN</button></div></div>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

const MAX_KMH = 150, MAX_MPS = MAX_KMH / 3.6, MAP_HALF = 2500;
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(62, innerWidth/innerHeight, 0.1, 6000);
const renderer = new THREE.WebGLRenderer({antialias:true, powerPreference:'high-performance'});
renderer.setSize(innerWidth, innerHeight); renderer.setPixelRatio(Math.min(devicePixelRatio, 1.75));
renderer.shadowMap.enabled = true; renderer.toneMapping = THREE.ACESFilmicToneMapping;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffd7ba, 0x2b3640, 1.5));
const sun = new THREE.DirectionalLight(0xffb57a, 2.5); sun.position.set(-240, 260, 180); sun.castShadow = true; scene.add(sun);

const hlL = new THREE.SpotLight(0xfff7d6, 0, 180, Math.PI/5, 0.45, 1.2);
const hlR = new THREE.SpotLight(0xfff7d6, 0, 180, Math.PI/5, 0.45, 1.2);
const hlTL = new THREE.Object3D(), hlTR = new THREE.Object3D();
scene.add(hlL, hlR, hlTL, hlTR); hlL.target = hlTL; hlR.target = hlTR;

const M = (c,r=.55,m=.15)=>new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m});
const glassMat = new THREE.MeshStandardMaterial({color:0x68c7e8,roughness:.08,metalness:.85,transparent:true,opacity:.55});
const boxG = new THREE.BoxGeometry(1,1,1), solids = [];
const blk = (p,x,y,z,sx,sy,sz,mat)=>{const o=new THREE.Mesh(boxG,mat);o.position.set(x,y,z);o.scale.set(sx,sy,sz);o.castShadow=o.receiveShadow=true;p.add(o);return o;};
const reg = (x,z,hw,hd)=>solids.push({x,z,hw,hd});

function textTex(lines, bg='#991b1b', fg='#fef08a', sub=''){
  const c=document.createElement('canvas');c.width=512;c.height=160;const x=c.getContext('2d');
  x.fillStyle=bg;x.fillRect(0,0,512,160);
  x.strokeStyle='#facc15';x.lineWidth=8;x.strokeRect(6,6,500,148);
  x.fillStyle=fg;x.textAlign='center';x.font='bold 48px Arial';x.fillText(lines,256,74);
  if(sub){x.fillStyle='#ffffff';x.font='bold 28px Arial';x.fillText(sub,256,124);}
  return new THREE.CanvasTexture(c);
}
function cmPortraitTex(){
  const c=document.createElement('canvas');c.width=320;c.height=200;const x=c.getContext('2d');
  x.fillStyle='#7f1d1d';x.fillRect(0,0,320,200);
  x.strokeStyle='#facc15';x.lineWidth=8;x.strokeRect(5,5,310,190);
  // Stylized silhouette emblem + label
  x.fillStyle='#fde68a';x.beginPath();x.arc(92,82,34,0,Math.PI*2);x.fill();
  x.fillRect(54,118,76,56);
  x.fillStyle='#fef08a';x.font='bold 34px Arial';x.fillText('CM VIJAY',145,96);
  x.fillStyle='#fff';x.font='20px Arial';x.fillText('TVK ARASU',145,136);
  return new THREE.CanvasTexture(c);
}

// Ground, Rameswaram Sea (8 km scaled) & Sri Lanka foreign zone
blk(scene,0,-0.35,0,7800,0.4,7800,M(0x2f5438,.96,0));
const water = new THREE.Mesh(new THREE.PlaneGeometry(7800,1320,24,16),new THREE.MeshStandardMaterial({color:0x0284c7,roughness:.15,metalness:.55,transparent:true,opacity:.82}));
water.rotation.x=-Math.PI/2;water.position.set(0,-0.62,1720);scene.add(water);

// Foreign-style Sri Lanka island across the strait
const sl = new THREE.Group(); sl.position.set(140,0,2440); scene.add(sl);
blk(sl,0,-0.1,0,1400,0.4,620,M(0x52796f,.9,.05));
for(let i=-4;i<=4;i++){
  blk(sl,i*120,28,-90+(i%2)*40,56,56,52,M(i%2?0xf4a261:0xe9c46a,.6,.2));
  reg(140+i*120,2440-90+(i%2)*40,28,26);
}

// Road grid + solid buildings
const roadMat=M(0x232933,.88,.05), stripeMat=M(0xf0f4f8,.6,0);
for(let k=-8;k<=8;k++){
  blk(scene,k*160,-0.02,0,24,0.12,2600,roadMat);
  blk(scene,0,-0.02,k*160,2600,0.12,24,roadMat);
  for(let d=-1200;d<=1200;d+=42){blk(scene,k*160,.05,d,.4,.04,12,stripeMat);blk(scene,d,.05,k*160,12,.04,.4,stripeMat);}
}
const bldCols=[0xf2efe9,0xd8c7b2,0x9aa5b1,0xc97b63,0x6b7f94,0xe6dcc8];
for(let x=-640;x<=640;x+=160)for(let z=-640;z<=640;z+=160){
  if((x===0&&z===0)||(x===-640&&z===480)||(x===-960&&z===-160))continue;
  const bx=x+52,bz=z+52,h=26+((Math.abs(x+z)*7)%55);
  blk(scene,bx,h/2,bz,34,h,34,M(bldCols[(Math.abs(x)+Math.abs(z))%bldCols.length],.72,.12));
  reg(bx,bz,17,17);
}

// Madurai Gopuram
const madurai=new THREE.Group();madurai.position.set(-620,0,420);scene.add(madurai);
for(let t=0;t<6;t++){const w=34-t*4.2,h=9;blk(madurai,0,t*h+h/2,0,w,h,w*.72,t%2?M(0xf59e0b):M(0xe11d48));}
reg(-620,420,18,14);

// Erode Collector Office + "I ❤️ ERODE" Landmark
blk(scene,-980,9,-190,54,18,32,M(0xe2e8f0,.65,.2)); reg(-980,-190,27,16);
const erodeSign=new THREE.Mesh(new THREE.PlaneGeometry(24,7),new THREE.MeshBasicMaterial({map:textTex('I ♥ ERODE','#0f172a','#ff4d6d','COLLECTORATE')}));
erodeSign.position.set(-980,6.5,-118);scene.add(erodeSign);

// Showrooms, Mechanic Sheds, Airport & Military Base
for(const[x,z]of[[90,-80],[-480,120],[520,260]]){blk(scene,x,4,z,34,8,22,M(0x0ea5e9,.4,.4));reg(x,z,17,11);}
for(const[x,z]of[[-90,-110],[-980,-120],[960,-140]]){blk(scene,x,3.5,z,24,7,18,M(0x475569,.6,.5));reg(x,z,12,9);}
const airport=new THREE.Group();airport.position.set(1080,0,-260);scene.add(airport);
blk(airport,0,-0.04,0,220,0.35,1480,M(0x2a313b,.9,.05));
for(let z=-680;z<=680;z+=55)blk(airport,0,.08,z,3.2,.05,22,stripeMat);
const mil=new THREE.Group();mil.position.set(-820,0,-640);scene.add(mil);
blk(mil,0,-0.03,0,360,0.3,360,M(0x3f4d3b,.92,.08));
const samTurrets=[];
for(const[tx,tz]of[[-150,-150],[150,-150],[-150,150],[150,150]]){const tg=new THREE.Group();tg.position.set(tx,0,tz);blk(tg,0,8,0,14,16,14,M(0x334155,.6,.4));mil.add(tg);samTurrets.push({pos:new THREE.Vector3(-820+tx,17,-640+tz),cd:Math.random()*2});reg(-820+tx,-640+tz,8,8);}

// Bus stops (includes Airport)
const busStops=[
  {name:'Chennai',x:0,z:80},{name:'Madurai',x:-620,z:420},{name:'Erode',x:-980,z:-120},
  {name:'Airport',x:1080,z:-120},{name:'Rameswaram',x:140,z:1100},{name:'Mumbai',x:-1180,z:-860}
];
let stopIdx=0, busAutopilot=false;

// Player + Short Pistol + Rotary Minigun
function makeHuman(shirtCol,pantsCol,skinCol=0xd19a78){
  const g=new THREE.Group(),skin=M(skinCol,.72,.04),shirt=M(shirtCol,.68,.08),pants=M(pantsCol,.78,.04);
  blk(g,0,.96,0,.48,.22,.28,pants);blk(g,0,1.24,0,.56,.42,.32,shirt);
  const head=new THREE.Mesh(new THREE.SphereGeometry(.21,16,14),skin);head.position.set(0,1.86,0);g.add(head);
  const armR=new THREE.Group();armR.position.set(.37,1.53,0);blk(armR,0,-.3,0,.15,.62,.15,shirt);g.add(armR);
  const legL=new THREE.Group();legL.position.set(-.14,.88,0);blk(legL,0,-.44,0,.2,.88,.22,pants);
  const legR=new THREE.Group();legR.position.set(.14,.88,0);blk(legR,0,-.44,0,.2,.88,.22,pants);
  g.add(legL,legR);return{group:g,armR,legL,legR};
}
const playerRig=makeHuman(0x1d4ed8,0x1e293b),player=playerRig.group;
const pistolMesh=blk(playerRig.armR,0,-.52,.14,.08,.1,.2,M(0x111827,.3,.85));
const minigunGroup=new THREE.Group();minigunGroup.position.set(0,-.54,.28);minigunGroup.visible=false;
const barrels=[];for(let i=0;i<6;i++){const a=i*Math.PI/3;barrels.push(blk(minigunGroup,Math.cos(a)*.11,Math.sin(a)*.11,.35,.045,.045,.95,M(0x334155,.25,.9)));}
playerRig.armR.add(minigunGroup);
player.position.set(0,0,14);scene.add(player);

// Vehicles with side mirrors, hinged door, TN Arasu Bus livery, Boats & Jets
const massMap={CHIRON:1900,ROADSTER:1650,TN_ARASU_BUS:9600,BOAT:7500,JET:6200,AIRLINER:12000,POLICE_CAR:1950,CHOPPER:3400,CAR:1550};
function makeVehicle(kind,color,citizenOnly=false){
  const g=new THREE.Group();let air=false,heli=false,boat=false,hw=1.35,hd=2.7;
  const doorL=new THREE.Group(), doorR=new THREE.Group();
  const wheel=(x,y,z,r,w)=>{const wh=new THREE.Mesh(new THREE.CylinderGeometry(r,r,w,12),M(0x11141a,.85,.15));wh.rotation.z=Math.PI/2;wh.position.set(x,y,z);g.add(wh);};
  if(kind==='BOAT'){
    boat=true;hw=2.8;hd=7.5;
    blk(g,0,.7,0,5.2,1.6,14.5,M(0xf8fafc,.4,.2));
    blk(g,0,2.1,-1.5,3.4,1.5,5.5,M(0x0284c7,.4,.3));
  }else if(kind==='JET'){
    air=true;hw=2.6;hd=6.5;
    blk(g,0,1.4,0,3.2,1.2,13,M(color,.25,.8));blk(g,0,1.3,-.6,16,.22,3.2,M(0x94a3b8));
  }else if(kind==='AIRLINER'){
    air=true;hw=3.2;hd=9;
    blk(g,0,2.4,0,4.8,3.2,18,M(0xf8fafc));blk(g,0,2.1,0,24,.35,4,M(0xcbd5e1));
  }else if(kind==='CHOPPER'){
    heli=true;hw=2.2;hd=4;
    blk(g,0,1.8,0,2.4,1.9,7.5,M(0x0f172a,.4,.7));
    const rotor=blk(g,0,3.1,0,10,.12,.45,M(0x334155));g.userData.rotor=rotor;
  }else if(kind==='TN_ARASU_BUS'){
    hw=1.85;hd=5.9;
    blk(g,0,1.65,0,3.0,2.4,11.2,M(0x991b1b,.45,.25));
    blk(g,0,1.05,0,3.08,0.52,11.28,M(0xfacc15,.4,.2));
    blk(g,0,2.12,0,2.78,0.72,10.6,glassMat);
    // Side mirrors
    blk(g,-1.72,2.05,4.7,0.55,0.45,0.22,M(0x0f172a));
    blk(g, 1.72,2.05,4.7,0.55,0.45,0.22,M(0x0f172a));
    // Front Tamil "TVK அரசு" board
    const frontBoard=new THREE.Mesh(new THREE.PlaneGeometry(2.3,0.68),new THREE.MeshBasicMaterial({map:textTex('TVK அரசு','#fef08a','#7f1d1d','TN ARASU')}));
    frontBoard.position.set(0,2.62,5.66);g.add(frontBoard);
    // Back "CM VIJAY" portrait plaque
    const backPlaque=new THREE.Mesh(new THREE.PlaneGeometry(2.4,1.35),new THREE.MeshBasicMaterial({map:cmPortraitTex()}));
    backPlaque.position.set(0,1.85,-5.66);backPlaque.rotation.y=Math.PI;g.add(backPlaque);
    doorL.position.set(-1.52,1.3,3.2);blk(doorL,0,0,-0.85,0.14,1.65,1.7,M(0x7f1d1d));
    doorR.position.set( 1.52,1.3,3.2);blk(doorR,0,0,-0.85,0.14,1.65,1.7,M(0x7f1d1d));
    g.add(doorL,doorR);
    for(const x of[-1.38,1.38])for(const z of[-3.4,3.3])wheel(x,.55,z,.55,.38);
  }else{
    hw=1.35;hd=2.65;
    const bodyCol=kind==='CHIRON'?0x0284c7:kind==='ROADSTER'?0xe11d48:color;
    blk(g,0,.68,0,2.3,.54,4.85,M(bodyCol,.14,.85));
    blk(g,0,1.22,-.35,1.92,.56,2.1,glassMat);
    blk(g,0,1.52,-.55,1.95,.12,1.55,M(bodyCol,.18,.8));
    blk(g,-1.32,1.02,.55,.38,.18,.2,M(0x111827));blk(g,1.32,1.02,.55,.38,.18,.2,M(0x111827));
    blk(g,0,.66,-2.45,1.8,.18,.12,M(0xff1e42)); // tail bar
    doorL.position.set(-1.16,.85,.55);blk(doorL,0,0,-.6,0.1,0.58,1.2,M(bodyCol,.14,.85));
    doorR.position.set( 1.16,.85,.55);blk(doorR,0,0,-.6,0.1,0.58,1.2,M(bodyCol,.14,.85));
    g.add(doorL,doorR);
    for(const x of[-1.12,1.12])for(const z of[-1.48,1.48])wheel(x,.42,z,.42,.28);
  }
  scene.add(g);
  return{type:kind,citizenOnly,mass:massMap[kind]||1550,group:g,doorL,doorR,doorAngle:0,doorTarget:0,hw,hd,speed:0,hp:100,air,heli,boat};
}

const tnBus=makeVehicle('TN_ARASU_BUS',0x991b1b);tnBus.group.position.set(0,0,54);
const chiron=makeVehicle('CHIRON',0x0284c7);chiron.group.position.set(14,0,20);
const roadster=makeVehicle('ROADSTER',0xe11d48,true);roadster.group.position.set(-14,0,20);
const boat1=makeVehicle('BOAT',0xf8fafc);boat1.group.position.set(140,-0.4,1160);
const boat2=makeVehicle('BOAT',0xf8fafc);boat2.group.position.set(220,-0.4,1580);
const jet1=makeVehicle('JET',0x64748b);jet1.group.position.set(1080,0,-120);
const airliner=makeVehicle('AIRLINER',0xf8fafc);airliner.group.position.set(1080,0,-480);
const vehicles=[tnBus,chiron,roadster,boat1,boat2,jet1,airliner];

const npcs=[...Array(30)].map((_,i)=>{const r=makeHuman(0x38bdf8,0x1f2937);r.group.position.set((Math.random()-.5)*1100,0,(Math.random()-.5)*1100);r.dir=new THREE.Vector3(Math.random()-.5,0,Math.random()-.5).normalize();r.hp=100;r.alive=true;scene.add(r.group);return r;});
const traffic=[...Array(36)].map((_,i)=>{const k=i%7===0?'TN_ARASU_BUS':i%3===0?'CHIRON':'CAR';const v=makeVehicle(k,0x94a3b8,false);v.axis=i%2?'z':'x';v.dir=i%4<2?1:-1;v.baseSpeed=18+(i%6)*3.2;const road=[-640,-480,-320,-160,0,160,320,480,640][i%9];v.group.position.set(v.axis==='x'?-1120+(i*61)%2240:road+v.dir*5,0,v.axis==='z'?-1120+(i*61)%2240:road+v.dir*5);v.group.rotation.y=v.axis==='x'?(v.dir>0?Math.PI/2:-Math.PI/2):(v.dir>0?0:Math.PI);return v;});
const policeCars=[...Array(3)].map((_,i)=>{const p=makeVehicle('POLICE_CAR',0x16243d);p.group.position.set(-80+i*30,0,-80);return p;});
const chopper=makeVehicle('CHOPPER',0x0f172a);chopper.group.position.set(-140,42,-160);chopper.group.visible=false;

// State
let active=null,weapon=1,gear=1,hp=100,cash=25000,wanted=0,dead=false,camMode=0,lightsOn=false,showInterior=true,killCamTimer=0,bustTimer=0,rpm=900,yaw=0,pitch=.22,last=performance.now(),fireCd=0,toastT=0;
let doorSeqTimer=0, pendingBoard=null, pendingExit=false;
const ammo={1:{mag:12,cap:12,reserve:96},2:{mag:180,cap:180,reserve:720}};
const keys={},toastEl=document.querySelector('#toast'),mCtx=document.querySelector('#minimap').getContext('2d'),dialCtx=document.querySelector('#rpmDial').getContext('2d');
const toast=(s)=>{toastEl.textContent=s;toastEl.style.display='block';toastT=2.4;};
const setWanted=(n)=>{wanted=Math.max(wanted,Math.min(5,n));document.querySelector('#wanted').textContent='★'.repeat(wanted)+'☆'.repeat(5-wanted);};
const syncWeapon=()=>{pistolMesh.visible=weapon===1;minigunGroup.visible=weapon===2;document.querySelector('#wep').textContent=weapon===2?'MINIGUN':'PISTOL';};

function collidesSolid(x,z,hw,hd){
  for(const b of solids)if(Math.abs(x-b.x)<b.hw+hw&&Math.abs(z-b.z)<b.hd+hd)return true;
  for(const v of [...vehicles,...policeCars,...traffic]){
    if(active&&v===active)continue;
    const p=v.group.position;
    if(Math.abs(x-p.x)<v.hw+hw&&Math.abs(z-p.z)<v.hd+hd)return true;
  }
  return false;
}

function teleportTo(x,z,toSL=false){
  const target=active?active.group:player;
  target.position.set(x,active?.boat?-0.4:(active?.air?4:0),z);
  target.rotation.y=0;
  document.querySelector('#travelBox').style.display='none';
  toast(toSL?'Arrived in Sri Lanka (8 km strait)':'Teleported');
}

document.querySelector('#go').onclick=()=>{
  document.querySelector('#overlay').style.display='none';
  for(const id of['#hud','#minimap','#bar','#xhair','#chatPanel'])document.querySelector(id).style.display=id==='#hud'?'flex':'block';
  renderer.domElement.requestPointerLock?.();pollChat();
};
document.querySelector('#btnTravel').onclick=()=>{const tb=document.querySelector('#travelBox');tb.style.display=tb.style.display==='flex'?'none':'flex';};
document.querySelectorAll('#travelBox button').forEach(b=>b.onclick=()=>{const[x,z,sl]=b.dataset.tp.split(',').map(Number);teleportTo(x,z,Boolean(sl));});
document.querySelector('#btnBoat').onclick=()=>{active=boat1;gear=1;teleportTo(140,1520,false);toast('Boarded Rameswaram Sea Boat → Sri Lanka');};
document.querySelector('#btnBusAuto').onclick=()=>{busAutopilot=!busAutopilot;toast(busAutopilot?'TN Arasu Autopilot ON':'Autopilot OFF');};
document.querySelector('#btnCam').onclick=()=>{camMode=(camMode+1)%3;};
document.querySelector('#btnDash').onclick=()=>{showInterior=!showInterior;};
document.querySelector('#btnLights').onclick=()=>{lightsOn=!lightsOn;};
document.querySelector('#respawn').onclick=()=>{dead=false;hp=100;wanted=0;bustTimer=0;setWanted(0);active=null;player.position.set(0,0,14);document.querySelector('#overlay').style.display='none';};
renderer.domElement.addEventListener('click',()=>{if(document.querySelector('#overlay').style.display==='none'&&!dead)renderer.domElement.requestPointerLock?.();});
addEventListener('mousemove',e=>{if(document.pointerLockElement===renderer.domElement){yaw-=e.movementX*.0024;pitch=THREE.MathUtils.clamp(pitch+e.movementY*.002,-.35,.75);}});
addEventListener('mousedown',e=>{if(e.button===0&&document.pointerLockElement===renderer.domElement)keys.Fire=true;});
addEventListener('mouseup',e=>{if(e.button===0)keys.Fire=false;});
addEventListener('keyup',e=>keys[e.code]=false);
addEventListener('keydown',e=>{
  if(document.activeElement?.tagName==='INPUT')return;
  keys[e.code]=true;if(dead||doorSeqTimer>0)return;
  if(active){
    if(e.code==='BracketRight')gear=Math.min(9,gear+1);
    if(e.code==='BracketLeft')gear=Math.max(-1,gear-1);
    if(e.code==='KeyR')gear=-1;
    if(e.code==='Digit1')gear=1;
  }else{
    if(e.code==='Digit1'){weapon=1;syncWeapon();}
    if(e.code==='Digit2'){weapon=2;syncWeapon();}
  }
  if(e.code==='KeyQ'){weapon=weapon===1?2:1;syncWeapon();}
  if(e.code==='KeyV')camMode=(camMode+1)%3;
  if(e.code==='KeyI')showInterior=!showInterior;
  if(e.code==='KeyL')lightsOn=!lightsOn;
  if(e.code==='KeyE'){
    if(active){active.doorTarget=1.05;doorSeqTimer=0.55;pendingExit=true;pendingBoard=null;toast('Opening door to exit...');return;}
    const v=vehicles.find(x=>x.group.position.distanceTo(player.position)<(x.type==='TN_ARASU_BUS'?11:8));
    if(v){v.doorTarget=1.05;doorSeqTimer=0.6;pendingBoard=v;pendingExit=false;toast('Opening door...');}
  }
});

function spawnBeam(from,to,color){
  const len=Math.max(.5,from.distanceTo(to));
  const beam=new THREE.Mesh(new THREE.CylinderGeometry(.07,.07,len,6),new THREE.MeshBasicMaterial({color}));
  beam.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0),to.clone().sub(from).normalize());
  beam.position.copy(from).add(to).multiplyScalar(.5);scene.add(beam);setTimeout(()=>scene.remove(beam),150);
}
function shoot(){
  const a=ammo[weapon];if(a.mag<=0){a.mag=a.cap;return;}a.mag--;
  const dir=new THREE.Vector3(-Math.sin(yaw)*Math.cos(pitch),Math.sin(pitch),-Math.cos(yaw)*Math.cos(pitch)).normalize();
  const origin=player.position.clone().add(new THREE.Vector3(0,1.6,0));
  let hit=origin.clone().addScaledVector(dir,80);
  for(const n of npcs){if(!n.alive)continue;const toN=n.group.position.clone().add(new THREE.Vector3(0,1.2,0)).sub(origin);const p=toN.dot(dir);if(p>0&&p<120&&toN.clone().addScaledVector(dir,-p).length()<1.6){hit=n.group.position.clone().add(new THREE.Vector3(0,1.2,0));n.hp-=weapon===2?60:120;if(n.hp<=0){n.alive=false;n.group.rotation.x=-Math.PI/2;cash+=1500;setWanted(wanted+1);killCamTimer=1.1;toast('KILL CUTSCENE • +₹ 1,500');}break;}}
  spawnBeam(origin.clone().addScaledVector(dir,.8),hit,weapon===2?0xff2a85:0x00f5d4);
}
function drawRPM(val){
  dialCtx.clearRect(0,0,64,64);dialCtx.strokeStyle='#38bdf8';dialCtx.lineWidth=3;dialCtx.beginPath();dialCtx.arc(32,32,26,Math.PI*.75,Math.PI*2.25);dialCtx.stroke();
  const f=Math.min(1,Math.max(0,(val-850)/6600)),ang=Math.PI*.75+f*Math.PI*1.5;
  dialCtx.strokeStyle=f>.83?'#ff3b5c':'#facc15';dialCtx.lineWidth=3;dialCtx.beginPath();dialCtx.moveTo(32,32);dialCtx.lineTo(32+Math.cos(ang)*22,32+Math.sin(ang)*22);dialCtx.stroke();
}

async function pollChat(){
  try{const r=await fetch('/api/chat');const d=await r.json();const el=document.querySelector('#chatLog');el.innerHTML=d.messages.slice(-18).map(m=>`<div><b>${m.user}:</b> ${m.text}</div>`).join('');el.scrollTop=el.scrollHeight;}catch{}
}
setInterval(pollChat,3500);
document.querySelector('#chatForm').onsubmit=async(e)=>{
  e.preventDefault();const inp=document.querySelector('#chatInput'),nm=document.querySelector('#chatName');
  const r=await fetch('/api/chat',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({user:nm.value,text:inp.value})});
  const d=await r.json();if(!r.ok)toast(d.error||'Blocked');else inp.value='';pollChat();
};

function tick(dt,now){
  if(dead)return;
  const simDt=dt*(killCamTimer>0?.35:1);
  if(killCamTimer>0){killCamTimer=Math.max(0,killCamTimer-dt);document.querySelector('#killCam').style.display='block';}else document.querySelector('#killCam').style.display='none';
  if(weapon===2)barrels.forEach(b=>b.rotation.z+=simDt*28);
  water.position.y=-0.62+Math.sin(now*.002)*.15;
  fireCd=Math.max(0,fireCd-simDt);if(keys.Fire&&!active&&fireCd<=0){shoot();fireCd=weapon===2?.1:.32;}

  // Hinged door animation & boarding sequence
  for(const v of [...vehicles,...policeCars,...traffic]){
    if(v!==active&&v!==pendingBoard)v.doorTarget=0;
    v.doorAngle=THREE.MathUtils.lerp(v.doorAngle,v.doorTarget,Math.min(1,simDt*10));
    if(v.doorL)v.doorL.rotation.y=-v.doorAngle;if(v.doorR)v.doorR.rotation.y=v.doorAngle;
  }
  if(doorSeqTimer>0){
    doorSeqTimer-=simDt;
    if(doorSeqTimer<=0){
      if(pendingExit&&active){
        const side=new THREE.Vector3(-Math.cos(active.group.rotation.y)*(active.hw+2.4),0,Math.sin(active.group.rotation.y)*(active.hw+2.4));
        player.position.copy(active.group.position).add(side);active.doorTarget=0;active=null;pendingExit=false;camMode=0;
      }else if(pendingBoard){
        active=pendingBoard;gear=1;active.doorTarget=0;pendingBoard=null;
        if(active.type==='POLICE_CAR')setWanted(wanted+1);
      }
    }
  }

  // TN Arasu Bus Autopilot (Chennai → Madurai → Erode → Airport → Rameswaram → Mumbai)
  if(busAutopilot){
    const st=busStops[stopIdx],toS=new THREE.Vector3(st.x-tnBus.group.position.x,0,st.z-tnBus.group.position.z);
    if(toS.length()<26){stopIdx=(stopIdx+1)%busStops.length;toast('TN Arasu Bus → '+busStops[stopIdx].name);}
    else{toS.normalize();const nx=tnBus.group.position.x+toS.x*MAX_MPS*.68*simDt,nz=tnBus.group.position.z+toS.z*MAX_MPS*.68*simDt;
      if(!collidesSolid(nx,nz,tnBus.hw,tnBus.hd)){tnBus.group.rotation.y=Math.atan2(toS.x,toS.z);tnBus.group.position.x=nx;tnBus.group.position.z=nz;}}
  }

  const fwd=new THREE.Vector3(-Math.sin(yaw),0,-Math.cos(yaw)),right=new THREE.Vector3(Math.cos(yaw),0,-Math.sin(yaw));
  if(!active){
    const mv=new THREE.Vector3();if(keys.KeyW)mv.add(fwd);if(keys.KeyS)mv.sub(fwd);if(keys.KeyD)mv.add(right);if(keys.KeyA)mv.sub(right);
    if(mv.lengthSq()>.001){mv.normalize();const nx=player.position.x+mv.x*(keys.ShiftLeft?13:7)*simDt,nz=player.position.z+mv.z*(keys.ShiftLeft?13:7)*simDt;
      if(!collidesSolid(nx,nz,.5,.5)){player.position.x=nx;player.position.z=nz;}
      player.rotation.y=Math.atan2(mv.x,mv.z);}
    rpm=900;hlL.intensity=hlR.intensity=0;
  }else{
    const v=active;
    if(v.air){
      if(keys.KeyW)v.speed=Math.min(MAX_MPS*1.8,v.speed+34*simDt);
      if(keys.KeyS)v.speed=Math.max(0,v.speed-24*simDt);
      const stIn=(keys.KeyA?1:0)-(keys.KeyD?1:0);
      v.group.rotation.y+=stIn*Math.min(1,v.speed/25)*1.1*simDt;
      const climb=((keys.Space?1:0)-(keys.ShiftLeft?1:0))*Math.min(1,v.speed/24)*16;
      v.group.position.y=Math.max(0,v.group.position.y+climb*simDt);
      const h=new THREE.Vector3(Math.sin(v.group.rotation.y),0,Math.cos(v.group.rotation.y));
      v.group.position.addScaledVector(h,v.speed*simDt);
    }else{
      if(v===tnBus&&busAutopilot)busAutopilot=false;
      const gCap=gear===-1?12:(gear/9)*MAX_MPS;
      const acc=(keys.KeyW?1:0)-(keys.KeyS?1:0),stIn=(keys.KeyA?1:0)-(keys.KeyD?1:0);
      v.speed+=acc*(16+gear*2.4)*simDt;v.speed*=Math.pow(keys.Space?.82:.965,simDt*60);
      v.speed=THREE.MathUtils.clamp(v.speed,gear===-1?-12:0,gCap);
      v.group.rotation.y+=stIn*2.1*Math.min(1,Math.abs(v.speed)/5)*simDt;
      const h=new THREE.Vector3(Math.sin(v.group.rotation.y),0,Math.cos(v.group.rotation.y));
      const nx=v.group.position.x+h.x*v.speed*simDt,nz=v.group.position.z+h.z*v.speed*simDt;
      if(!collidesSolid(nx,nz,v.hw,v.hd)){v.group.position.x=nx;v.group.position.z=nz;}
      else{v.speed*=-.25;v.hp=Math.max(0,v.hp-5);}
      if(v.boat)v.group.position.y=-0.4+Math.sin(now*.002)*.15;
    }
    player.position.copy(v.group.position);player.rotation.y=v.group.rotation.y;
    const kmh=Math.abs(v.speed)*3.6;
    rpm=THREE.MathUtils.lerp(rpm,1050+((kmh%22)/22)*5600+(keys.KeyW?650:0),Math.min(1,simDt*10));
    const rv=new THREE.Vector3(Math.cos(v.group.rotation.y),0,-Math.sin(v.group.rotation.y)),h=new THREE.Vector3(Math.sin(v.group.rotation.y),0,Math.cos(v.group.rotation.y));
    const base=v.group.position.clone().add(new THREE.Vector3(0,1.2,0));
    hlL.position.copy(base).addScaledVector(rv,-.9).addScaledVector(h,2.2);hlR.position.copy(base).addScaledVector(rv,.9).addScaledVector(h,2.2);
    hlTL.position.copy(hlL.position).addScaledVector(h,65);hlTR.position.copy(hlR.position).addScaledVector(h,65);
    hlL.intensity=hlR.intensity=lightsOn?16:0;
  }

  // Traffic & Police (never board citizen-only Roadster)
  traffic.forEach(v=>{v.group.position[v.axis]+=Math.min(MAX_MPS*.96,v.baseSpeed)*simDt*v.dir;if(Math.abs(v.group.position[v.axis])>1200)v.group.position[v.axis]=-1200*v.dir;});
  if(wanted>0){
    chopper.group.visible=true;if(chopper.group.userData.rotor)chopper.group.userData.rotor.rotation.y+=simDt*32;
    const toP=player.position.clone().sub(chopper.group.position);toP.y=28-chopper.group.position.y;
    if(toP.length()>10){toP.normalize();chopper.group.position.addScaledVector(toP,simDt*26);}
    for(const p of policeCars){const d=player.position.clone().sub(p.group.position);d.y=0;if(d.length()>6){d.normalize();const nx=p.group.position.x+d.x*simDt*24,nz=p.group.position.z+d.z*simDt*24;if(!collidesSolid(nx,nz,p.hw,p.hd)){p.group.position.x=nx;p.group.position.z=nz;}p.group.rotation.y=Math.atan2(d.x,d.z);}if(d.length()<7&&(!active||Math.abs(active.speed)<2))bustTimer+=simDt;}
    if(bustTimer>=1.8){dead=true;document.querySelector('#endTitle').textContent='BUSTED';document.querySelector('#endSub').textContent='Sustained police lock';document.querySelector('#overlay').style.display='grid';}
  }else chopper.group.visible=false;

  for(const t of samTurrets){if(player.position.distanceTo(t.pos)<380){t.cd-=simDt;if(t.cd<=0){t.cd=1.4;spawnBeam(t.pos,player.position.clone().add(new THREE.Vector3(0,1.5,0)),0xff5400);}}}

  const w=166,sc=w/5400;mCtx.clearRect(0,0,w,w);
  mCtx.fillStyle='#0284c7';mCtx.fillRect(0,w/2+1060*sc,w,w);
  mCtx.fillStyle='#22c55e';mCtx.fillRect(w/2+tnBus.group.position.x*sc-3,w/2+tnBus.group.position.z*sc-3,6,6);
  mCtx.fillStyle='#fff';mCtx.beginPath();mCtx.arc(w/2+player.position.x*sc,w/2+player.position.z*sc,4,0,Math.PI*2);mCtx.fill();

  const isCockpit=Boolean(active&&camMode===1);
  document.querySelector('#windshield').style.display=isCockpit?'block':'none';
  document.querySelector('#carScreen').style.display=(active&&showInterior)?'block':'none';
  document.querySelector('#dash').style.display=active?'flex':'none';
  if(active){
    const h=new THREE.Vector3(Math.sin(active.group.rotation.y),0,Math.cos(active.group.rotation.y));
    if(isCockpit){camera.position.copy(active.group.position).add(new THREE.Vector3(0,active.type==='TN_ARASU_BUS'?2.6:1.65,0)).addScaledVector(h,.5);camera.lookAt(active.group.position.clone().add(new THREE.Vector3(0,1.6,0)).addScaledVector(h,35));}
    else if(camMode===2){camera.position.lerp(active.group.position.clone().add(new THREE.Vector3(0,2.8,0)).addScaledVector(h,-5.5),.22);camera.lookAt(active.group.position.clone().add(new THREE.Vector3(0,1.2,0)).addScaledVector(h,20));}
    else{camera.position.lerp(active.group.position.clone().add(new THREE.Vector3(Math.sin(yaw)*15,4.5+pitch*5,Math.cos(yaw)*15)),.16);camera.lookAt(active.group.position.clone().add(new THREE.Vector3(0,1.5,0)));}
    const kmh=Math.round(Math.abs(active.speed)*3.6);
    drawRPM(rpm);
    document.querySelector('#dGear').textContent=gear===-1?'R':'G'+gear;
    document.querySelector('#dRpm').textContent='RPM '+Math.round(rpm);
    document.querySelector('#dSpd').textContent=kmh+' KM/H';
    document.querySelector('#dGas').className='pill'+(keys.KeyW?' on':'');
    document.querySelector('#dBrk').className='pill'+((keys.KeyS||keys.Space)?' on':'');
    const zone=player.position.z>2120?'SRI LANKA (8km)':player.position.distanceTo(new THREE.Vector3(-980,0,-150))<220?'ERODE':busStops[stopIdx].name.toUpperCase();
    document.querySelector('#csZone').textContent=zone;
    document.querySelector('#csTele').textContent=`${active.type} • V8 • Gear ${gear} • ${kmh}/${MAX_KMH} km/h`;
    document.querySelector('#dAlt').style.display=active.air?'inline-block':'none';
    if(active.air)document.querySelector('#dAlt').textContent='ALT '+Math.round(active.group.position.y)+'m';
  }else{
    camera.position.lerp(player.position.clone().add(new THREE.Vector3(Math.sin(yaw)*7.5,3.2+pitch*5.2,Math.cos(yaw)*7.5)),.16);
    camera.lookAt(player.position.clone().add(new THREE.Vector3(0,1.5,0)));
  }

  const a=ammo[weapon];
  document.querySelector('#mission').textContent=`Bus Stop: ${busStops[stopIdx].name} • Cap ${MAX_KMH} km/h • Gears 1–9`;
  document.querySelector('#hp').textContent='HP '+Math.round(hp);
  document.querySelector('#ammo').textContent=`${a.mag}/${a.reserve}`;
  document.querySelector('#veh').textContent=active?active.type:'ON FOOT';
  document.querySelector('#spd').textContent=(active?Math.round(Math.abs(active.speed)*3.6):0)+' km/h';
  document.querySelector('#dmg').textContent=(active?Math.round(100-active.hp):0)+'%';
  document.querySelector('#cash').textContent='₹ '+cash.toLocaleString('en-IN');
  if(toastT>0&&(toastT-=dt)<=0)toastEl.style.display='none';
}
(function loop(now){requestAnimationFrame(loop);tick(Math.min(.04,(now-last)/1000),now);last=now;renderer.render(scene,camera);})(performance.now());
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);});
</script></body></html>"""

class H(BaseHTTPRequestHandler):
    def _send(self, code, body, ctype="application/json; charset=utf-8"):
        raw = body.encode() if isinstance(body, str) else body
        self.send_response(code); self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(raw))); self.end_headers(); self.wfile.write(raw)
    def do_GET(self):
        if urlparse(self.path).path == "/api/chat":
            with CHAT_LOCK:
                self._send(200, json.dumps({"messages": CHAT_LOG[-40:]}))
            return
        self._send(200, PAGE, "text/html; charset=utf-8")
    def do_POST(self):
        if urlparse(self.path).path != "/api/chat":
            self._send(404, '{"error":"Not found"}'); return
        n = int(self.headers.get("Content-Length", "0"))
        data = json.loads(self.rfile.read(n) or b"{}")
        msg, err = sanitize_message(data.get("user", ""), data.get("text", ""))
        if err:
            self._send(400, json.dumps({"error": err})); return
        with CHAT_LOCK:
            CHAT_LOG.append(msg)
        self._send(200, json.dumps({"ok": True}))
    def log_message(self, *a): pass

def main():
    s = ThreadingHTTPServer((HOST, PORT), H)
    print(f"ALLWIN NEON CITY running on http://127.0.0.1:{PORT} (LAN/Tunnel ready on 0.0.0.0:{PORT})")
    threading.Timer(1.0, lambda: webbrowser.open(f"http://127.0.0.1:{PORT}")).start()
    try: s.serve_forever()
    except KeyboardInterrupt: pass
    finally: s.server_close()

if __name__ == "__main__": main()
