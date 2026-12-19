[index.html](https://github.com/user-attachments/files/36600164/index.html)
# smart-umbrella<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>المظلة الشمسية الذكية</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600&family=Readex+Pro:wght@500;600&display=swap">
<style>
/* Layout concept: a live 3D stage (sticky on desktop) beside an engineer's control panel.
   Palette: cool grey-teal paper, deep photovoltaic blue lives only in the 3D panels, solar amber as the single accent. */
:root{
  --f-display:'Readex Pro','IBM Plex Sans Arabic',system-ui,'Segoe UI',Tahoma,sans-serif;
  --f-body:'IBM Plex Sans Arabic',system-ui,'Segoe UI',Tahoma,sans-serif;
  --bg:#ECF0F1; --surface:#FFFFFF; --surface-2:#E2E9EB; --fg:#12212A; --muted:#566872; --line:#CAD3D7;
  --accent:#A86400; --on-accent:#FFFFFF; --accent-soft:#F7E8C8;
  --ok:#1B8556; --alert:#C53030; --warn:#A86400;
  --sky-top:#C9DFEA; --sky-bottom:#EAF2F5; --chip-bg:rgba(255,255,255,.88);
  --ground:#D8CBAE; --grid:#BDAF8C; --rain:#6F98B3; --hemi:0.65;
  color-scheme:light;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0D1519; --surface:#152127; --surface-2:#1F2E36; --fg:#E4EDF0; --muted:#8CA1AB; --line:#2A3B44;
    --accent:#F0B24A; --on-accent:#1B1300; --accent-soft:#3A2E12;
    --ok:#4CCB8E; --alert:#FF7A70; --warn:#F0B24A;
    --sky-top:#0A1822; --sky-bottom:#1A2E3A; --chip-bg:rgba(13,21,25,.84);
    --ground:#3A382F; --grid:#55513F; --rain:#8FB4CC; --hemi:0.45;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0D1519; --surface:#152127; --surface-2:#1F2E36; --fg:#E4EDF0; --muted:#8CA1AB; --line:#2A3B44;
  --accent:#F0B24A; --on-accent:#1B1300; --accent-soft:#3A2E12;
  --ok:#4CCB8E; --alert:#FF7A70; --warn:#F0B24A;
  --sky-top:#0A1822; --sky-bottom:#1A2E3A; --chip-bg:rgba(13,21,25,.84);
  --ground:#3A382F; --grid:#55513F; --rain:#8FB4CC; --hemi:0.45;
  color-scheme:dark;
}
[hidden]{display:none!important}
*{box-sizing:border-box}
body{
  margin:0;background:var(--bg);color:var(--fg);font:15px/1.65 var(--f-body);direction:rtl;
  padding-left:max(16px,env(safe-area-inset-left,0px));
  padding-right:max(16px,env(safe-area-inset-right,0px));
  padding-block:20px 48px;
}
button,input{font-family:inherit}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.shell{max-width:1180px;margin-inline:auto;display:grid;gap:18px}
.head h1{margin:0;font:600 clamp(1.55rem,5.4vw,2.2rem)/1.2 var(--f-display);text-wrap:balance}
.head p{margin:8px 0 0;color:var(--muted);max-width:62ch}
.main{display:grid;gap:16px;grid-template-columns:minmax(0,1fr);align-items:start}
.stagecol,.side{display:grid;gap:14px;min-width:0}
@media (min-width:960px){
  .main{grid-template-columns:minmax(0,1.5fr) minmax(340px,1fr);gap:22px}
  .stagecol{position:sticky;top:16px}
}

/* stage */
.stage{position:relative;height:clamp(340px,60vh,620px);border-radius:14px;overflow:hidden;border:1px solid var(--line);background:linear-gradient(var(--sky-top),var(--sky-bottom))}
.stage canvas{display:block;width:100%;height:100%;touch-action:none;outline:none}
.chip{position:absolute;inset-block-start:10px;inset-inline-start:10px;z-index:3;display:flex;align-items:center;gap:8px;max-width:calc(100% - 20px);padding:6px 12px;border-radius:999px;background:var(--chip-bg);border:1px solid var(--line);font-size:13px;font-weight:500;pointer-events:none}
.chip i{width:9px;height:9px;border-radius:50%;background:var(--muted);flex:none}
.chip[data-level="ok"] i{background:var(--ok)}
.chip[data-level="warn"] i{background:var(--warn)}
.chip[data-level="alert"] i{background:var(--alert)}
#dots{position:absolute;inset:0;z-index:2;pointer-events:none}
.dot{position:absolute;left:0;top:0;width:26px;height:26px;margin:-13px 0 0 -13px;padding:0;border-radius:50%;border:2px solid var(--surface);background:var(--accent);color:var(--on-accent);font:600 12px/1 var(--f-body);display:grid;place-items:center;cursor:pointer;pointer-events:auto;will-change:transform}
.dot.on{box-shadow:0 0 0 4px var(--accent-soft),0 0 0 6px var(--accent)}
.dot[hidden]{display:none}
.hint,.partcap{position:absolute;z-index:3;inset-inline:10px;inset-block-end:8px;pointer-events:none}
.hint{text-align:center;font-size:12px;color:var(--muted)}
.partcap{padding:10px 12px;border-radius:10px;background:var(--chip-bg);border:1px solid var(--line);font-size:13px;line-height:1.55}
.partcap b{display:block;font-family:var(--f-display);font-weight:600;margin-bottom:2px}
.fallback{position:absolute;inset:0;display:grid;place-items:center;padding:24px;text-align:center;color:var(--muted)}
.fallback[hidden]{display:none}

/* readouts */
.reads{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}
.read{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:10px 12px;display:grid;gap:2px;align-content:start;min-width:0}
.read .k{font-size:12px;color:var(--muted)}
.read .v{font:600 1.35rem/1.25 var(--f-display);font-variant-numeric:tabular-nums}
.read .v small{font:500 .75rem var(--f-body);color:var(--muted)}
.read .s{font-size:11.5px;color:var(--muted);line-height:1.4}
.bar{display:block;height:6px;border-radius:3px;background:var(--surface-2);overflow:hidden;margin-block:4px 2px}
.bar i{display:block;height:100%;width:40%;background:var(--ok);transition:background .2s}

/* panels */
.panel{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:4px 16px 16px;min-width:0}
.grp{display:grid;gap:10px;padding-top:16px}
.grp+.grp{border-top:1px solid var(--line);margin-top:16px}
.grp h2{margin:0;font:600 .98rem/1.3 var(--f-display)}
.note{margin:0;font-size:13px;color:var(--muted);line-height:1.55}
.seg{display:flex;gap:2px;padding:3px;border-radius:10px;background:var(--surface-2)}
.seg button{flex:1;min-height:40px;padding:0 10px;border:0;border-radius:8px;background:transparent;color:var(--muted);font:500 14px var(--f-body);cursor:pointer}
.seg button[aria-pressed="true"]{background:var(--surface);color:var(--fg);font-weight:600;box-shadow:0 1px 3px rgba(0,0,0,.16)}
.timerow{display:flex;align-items:center;gap:10px}
.rng{display:grid;gap:2px}
.rng .lbl{display:flex;justify-content:space-between;gap:8px;font-size:14px}
.rng .lbl output{color:var(--muted);font-variant-numeric:tabular-nums}
input[type="range"]{width:100%;height:28px;margin:0;accent-color:var(--accent)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:44px;padding:0 16px;border:0;border-radius:10px;background:var(--accent);color:var(--on-accent);font:600 14px var(--f-body);cursor:pointer}
.btn:disabled{opacity:.45;cursor:not-allowed}
.btn.icon{width:44px;padding:0;flex:none}
.btn.ghost{background:var(--surface-2);color:var(--fg)}
.btn[hidden],svg[hidden]{display:none}
.sw{position:relative;display:flex;align-items:center;justify-content:space-between;gap:12px;min-height:44px;cursor:pointer;font-size:14.5px}
.sw input{position:absolute;opacity:0;width:1px;height:1px}
.sw .tr{position:relative;flex:none;width:44px;height:26px;border-radius:13px;background:var(--surface-2);border:1px solid var(--line);transition:background .15s,border-color .15s}
.sw .tr::after{content:"";position:absolute;inset-block-start:3px;inset-inline-start:3px;width:18px;height:18px;border-radius:50%;background:var(--muted);transition:inset-inline-start .15s,background .15s}
.sw input:checked+.tr{background:var(--accent-soft);border-color:var(--accent)}
.sw input:checked+.tr::after{inset-inline-start:21px;background:var(--accent)}
.sw input:focus-visible+.tr{outline:2px solid var(--accent);outline-offset:2px}
.sw input:disabled+.tr{opacity:.5}
.sw small{display:block;font-size:12px;color:var(--muted);line-height:1.4}

/* chart */
.chartbox{display:grid;gap:8px}
.chartbox svg{width:100%;height:auto;display:block;direction:ltr}
.chartbox text{fill:var(--muted);font:11px var(--f-body)}
.chartbox .gl{stroke:var(--line);stroke-width:1}
.chartbox .lt{stroke:var(--accent);stroke-width:2.2;fill:none;stroke-linejoin:round}
.chartbox .lf{stroke:var(--muted);stroke-width:1.6;fill:none;stroke-dasharray:4 4}
.chartbox .ar{fill:var(--accent);opacity:.14}
.chartbox .cur{stroke:var(--fg);stroke-width:1;opacity:.5}
.chartbox .cd{fill:var(--accent);stroke:var(--surface);stroke-width:2}
.key{display:flex;gap:16px;flex-wrap:wrap;font-size:13px;color:var(--muted)}
.key span{display:inline-flex;align-items:center;gap:6px}
.key i{display:block;width:18px;height:0;border-top:3px solid var(--accent)}
.key i.f{border-top:2px dashed var(--muted)}

/* parts */
.parts ol{list-style:none;margin:0;padding:0;display:grid;gap:2px}
.partbtn{width:100%;display:flex;align-items:center;gap:10px;min-height:44px;padding:0 6px;border:0;border-radius:8px;background:transparent;color:var(--fg);font:500 14px var(--f-body);text-align:start;cursor:pointer}
.partbtn b{flex:none;width:24px;height:24px;border-radius:50%;display:grid;place-items:center;background:var(--accent);color:var(--on-accent);font-size:12px}
.partbtn[aria-expanded="true"]{background:var(--surface-2)}
.partdesc{margin:4px 0 10px;margin-inline-start:40px;font-size:13.5px;color:var(--muted);line-height:1.65}
.partdesc[hidden]{display:none}
.foot{margin:0;font-size:13px;color:var(--muted);max-width:80ch}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="shell" dir="rtl" lang="ar">
  <header class="head">
    <h1>المظلة الشمسية الذكية</h1>
    <p>نموذج أولي ثلاثي الأبعاد. أدِر المظلة بإصبعك، وحرّك الشمس عبر ساعات اليوم، وجرّب الرياح والمطر والغبار لترى كيف تتصرف.</p>
  </header>

  <div class="main">
    <div class="stagecol">
      <div class="stage" id="stage">
        <div class="chip" id="chip" data-level="ok"><i></i><span id="chipTxt">مفتوحة</span></div>
        <div id="dots"></div>
        <div class="hint" id="hint">اسحب للتدوير · إصبعان للتقريب · الأرقام تشير إلى المكونات</div>
        <div class="partcap" id="partCap" hidden aria-live="polite"></div>
        <div class="fallback" id="fallback" hidden>تعذّر تشغيل العرض ثلاثي الأبعاد على هذا الجهاز أو المتصفح.</div>
      </div>
      <div class="reads">
        <div class="read">
          <span class="k">الإنتاج الآن</span>
          <span class="v"><b id="rP">0</b> <small>واط</small></span>
          <span class="s" id="rPs">تقديري</span>
        </div>
        <div class="read">
          <span class="k">البطارية</span>
          <span class="v"><b id="rB">40</b><small>%</small></span>
          <span class="bar"><i id="rBar"></i></span>
          <span class="s" id="rBms">طبيعي</span>
        </div>
        <div class="read">
          <span class="k">مكسب التتبع</span>
          <span class="v"><b id="rG">—</b></span>
          <span class="s" id="rGs">مقارنة بألواح ثابتة</span>
        </div>
      </div>
    </div>

    <div class="side">
      <section class="panel" aria-label="لوحة التحكم">
        <div class="grp">
          <h2>الشمس والوقت</h2>
          <div class="rng">
            <div class="lbl"><label for="hour">وقت اليوم</label><output id="hourOut">10:00 ص</output></div>
            <div class="timerow">
              <button type="button" class="btn icon ghost" id="play" aria-label="تشغيل دورة اليوم">
                <svg id="icPlay" width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M7 4.5v15a1 1 0 0 0 1.5.86l12-7.5a1 1 0 0 0 0-1.72l-12-7.5A1 1 0 0 0 7 4.5z"/></svg>
                <svg id="icPause" width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true" hidden><rect x="6" y="4" width="4.5" height="16" rx="1"/><rect x="13.5" y="4" width="4.5" height="16" rx="1"/></svg>
              </button>
              <input type="range" id="hour" min="6" max="18" step="0.05" value="10">
            </div>
          </div>
          <div class="seg" id="seasonSeg" role="group" aria-label="الموسم">
            <button type="button" data-v="winter" aria-pressed="true">شتاء</button>
            <button type="button" data-v="summer" aria-pressed="false">صيف</button>
          </div>
          <p class="note">ارتفاع الشمس تقريبي لخط عرض الرياض.</p>
        </div>

        <div class="grp">
          <h2>المظلة</h2>
          <div class="seg" id="openSeg" role="group" aria-label="الفتح والإغلاق">
            <button type="button" data-v="1" aria-pressed="true">فتح</button>
            <button type="button" data-v="0" aria-pressed="false">إغلاق</button>
          </div>
          <div class="seg" id="modeSeg" role="group" aria-label="وضع التشغيل">
            <button type="button" data-v="auto" aria-pressed="true">تلقائي</button>
            <button type="button" data-v="manual" aria-pressed="false">يدوي</button>
          </div>
          <p class="note" id="modeHint"></p>
          <label class="sw"><span>تتبع الشمس</span><input type="checkbox" id="trackSw" checked><span class="tr"></span></label>
          <label class="sw"><span>المراوح<small id="fanHint"></small></span><input type="checkbox" id="fanSw"><span class="tr"></span></label>
          <label class="sw"><span>شحن الأجهزة</span><input type="checkbox" id="chargeSw" checked><span class="tr"></span></label>
          <button type="button" class="btn" id="cleanBtn"><span id="cleanTxt">تنظيف الألواح بالفرشاة</span></button>
        </div>

        <div class="grp">
          <h2>الظروف المحيطة</h2>
          <div class="rng">
            <div class="lbl"><label for="wind">سرعة الرياح</label><output id="windOut">12 كم/س</output></div>
            <input type="range" id="wind" min="0" max="70" step="1" value="12">
            <p class="note" id="windHint"></p>
          </div>
          <div class="rng">
            <div class="lbl"><label for="temp">درجة الحرارة</label><output id="tempOut">34°م</output></div>
            <input type="range" id="temp" min="20" max="50" step="1" value="34">
          </div>
          <label class="sw"><span>مطر</span><input type="checkbox" id="rainSw"><span class="tr"></span></label>
          <div class="rng">
            <div class="lbl"><label for="dust">الغبار على الألواح</label><output id="dustOut">15%</output></div>
            <input type="range" id="dust" min="0" max="100" step="1" value="15">
          </div>
          <div class="rng">
            <div class="lbl"><label for="soc">مستوى البطارية (للتجربة)</label><output id="socOut">40%</output></div>
            <input type="range" id="soc" min="0" max="100" step="1" value="40">
          </div>
          <label class="sw"><span>إظهار أرقام المكونات</span><input type="checkbox" id="partsSw" checked><span class="tr"></span></label>
        </div>
      </section>

      <section class="panel chartbox" aria-label="منحنى إنتاج اليوم">
        <div class="grp">
          <h2>إنتاج اليوم المقدّر</h2>
          <div class="key"><span><i></i>مع تتبع الشمس</span><span><i class="f"></i>ألواح ثابتة</span></div>
          <div id="chart" role="img" aria-label="منحنى الإنتاج بالكيلوواط من السادسة صباحًا حتى السادسة مساءً"></div>
          <p class="note" id="energy"></p>
        </div>
      </section>

      <section class="panel parts" aria-label="مكونات المظلة">
        <div class="grp">
          <h2>مكونات المظلة</h2>
          <ol id="partsList"></ol>
        </div>
      </section>
    </div>
  </div>

  <p class="foot">كل الأرقام في هذا النموذج محاكاة تقريبية وليست قياسات حقيقية: كفاءة اللوح 20%، وحد الإغلاق التلقائي 40 كم/س، وتشغيل المراوح عند 35°م، وسعة البطارية 5 كيلوواط ساعة. يمكن تغيير هذه القيم عند اعتماد مواصفات المشروع النهائية.</p>
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
<script>
(function(){
'use strict';
var $ = function(id){ return document.getElementById(id); };
var stage = $('stage'), fallback = $('fallback');
if (!window.THREE || !THREE.OrbitControls) { fallback.hidden = false; return; }

/* ---------- helpers & constants ---------- */
var clamp = function(v,a,b){ return Math.min(b, Math.max(a, v)); };
var lerp = function(a,b,t){ return a + (b-a)*t; };
var ease = function(t){ t = clamp(t,0,1); return t*t*(3-2*t); };
var RAD = Math.PI/180;
var fmt = function(n){ return Math.round(n).toLocaleString('en-US'); };
var reduceMotion = window.matchMedia && matchMedia('(prefers-reduced-motion: reduce)').matches;

var NP = 8, L = 1.5, RH = 0.13, DEPTH = 0.035;
var D_OPEN = 9*RAD, D_CLOSED = 86*RAD, W_CLOSED = 0.07;
var HUB_Y = 3.0, MAX_TILT = 25*RAD;
var EFF = 0.2, WIND_LIMIT = 40, TEMP_FAN = 35, BATT_WH = 5000;
var LOAD_BASE = 6, LOAD_FAN = 48, LOAD_CHARGE = 15, DAY_SPEED = 0.25;
var EMAX = { winter: 42*RAD, summer: 88*RAD };
var T24 = Math.tan(Math.PI/8), COS_O = Math.cos(D_OPEN);
var hw = function(x){ return (RH + x*COS_O)*T24 - 0.006; };
var PANEL_AREA = 2*(RH*L + COS_O*L*L/2)*T24 - 0.012*L;

var S = { hour:10, playing:false, season:'winter', openCmd:true, tracking:true, mode:'auto',
  fansManual:false, charge:true, wind:12, temp:34, rain:false, dust:0.15, soc:0.4, showParts:true };
var R = { openT:1, targetOpen:true, autoClosed:false, cleaning:false, cleanP:0, dust0:0, fanW:0,
  fansOn:false, chargeOn:false, bms:'ok', P:0, Pfix:0, load:LOAD_BASE };

/* ---------- sun & power model ---------- */
function sunVec(h, emax){
  var f = clamp((h-6)/12, 0, 1), e = emax*Math.sin(Math.PI*f), a = Math.PI*f, ce = Math.cos(e);
  return new THREE.Vector3(ce*Math.cos(a), Math.sin(e), ce*Math.sin(a));
}
function dni(sinE){
  if (sinE <= 0.01) return 0;
  var am = Math.min(38, 1/sinE);
  return 1353*Math.pow(0.7, Math.pow(am, 0.678));
}
var UP = new THREE.Vector3(0,1,0), IDENT = new THREE.Quaternion(), _n = new THREE.Vector3();
function tiltTarget(sv, track){
  var q = new THREE.Quaternion();
  if (!track || sv.y <= 0.02) return q;
  var t = sv.clone(), ang = Math.acos(clamp(sv.y,-1,1));
  if (ang > MAX_TILT){
    var hl = Math.hypot(sv.x, sv.z) || 1;
    t.set(sv.x/hl*Math.sin(MAX_TILT), Math.cos(MAX_TILT), sv.z/hl*Math.sin(MAX_TILT));
  }
  return q.setFromUnitVectors(UP, t.normalize());
}
function prodW(sv, q, open, dust, rain){
  var e = ease(open), d = lerp(D_CLOSED, D_OPEN, e), ws = lerp(W_CLOSED, 1, e);
  var irr = dni(sv.y)*(rain ? 0.15 : 1);
  if (irr <= 0) return 0;
  var sd = Math.sin(d), cd = Math.cos(d), s = 0;
  for (var i=0;i<NP;i++){
    var ph = i*2*Math.PI/NP;
    _n.set(sd*Math.cos(ph), cd, sd*Math.sin(ph)).applyQuaternion(q);
    var c = _n.dot(sv);
    if (c > 0) s += c;
  }
  return s*PANEL_AREA*ws*irr*EFF*(1 - 0.4*dust);
}

/* ---------- renderer / scene ---------- */
var renderer;
try { renderer = new THREE.WebGLRenderer({ antialias:true, alpha:true }); }
catch(err){ fallback.hidden = false; return; }
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.setClearColor(0x000000, 0);
stage.insertBefore(renderer.domElement, stage.firstChild);

var scene = new THREE.Scene();
var camera = new THREE.PerspectiveCamera(42, 1, 0.1, 100);
var controls = new THREE.OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1.6, 0);
controls.enableDamping = true;
controls.enablePan = false;
controls.minDistance = 4;
controls.maxDistance = 16;
controls.maxPolarAngle = Math.PI*0.495;

var hemi = new THREE.HemisphereLight(0xdfeaf5, 0x8a8372, 0.65);
scene.add(hemi);
var sun = new THREE.DirectionalLight(0xffffff, 1.1);
sun.castShadow = true;
sun.shadow.mapSize.set(2048, 2048);
var sc = sun.shadow.camera; sc.left = -6; sc.right = 6; sc.top = 6; sc.bottom = -6; sc.near = 1; sc.far = 32; sc.updateProjectionMatrix();
sun.shadow.bias = -0.0004; sun.shadow.normalBias = 0.02;
scene.add(sun);

/* ground */
var groundMat = new THREE.MeshStandardMaterial({ color:0xd8cbae, roughness:1, metalness:0 });
var ground = new THREE.Mesh(new THREE.CylinderGeometry(5.2,5.2,0.14,72), groundMat);
ground.position.y = -0.07; ground.receiveShadow = true; scene.add(ground);
var grid = null;

/* rain */
var rainMat = new THREE.LineBasicMaterial({ color:0x7aa0b8, transparent:true, opacity:0.6 });
var NR = 500, rainPos = new Float32Array(NR*6), rx = [], rz = [], ry = [];
(function(){
  for (var i=0;i<NR;i++){
    var x, z;
    do { x = (Math.random()*2-1)*5; z = (Math.random()*2-1)*5; } while (x*x+z*z > 25);
    rx.push(x); rz.push(z); ry.push(Math.random()*7);
  }
})();
var rainGeo = new THREE.BufferGeometry();
rainGeo.setAttribute('position', new THREE.BufferAttribute(rainPos, 3));
var rainLines = new THREE.LineSegments(rainGeo, rainMat);
rainLines.frustumCulled = false; rainLines.visible = false; scene.add(rainLines);
function writeRain(){
  for (var i=0;i<NR;i++){
    var o = i*6;
    rainPos[o] = rx[i]; rainPos[o+1] = ry[i]; rainPos[o+2] = rz[i];
    rainPos[o+3] = rx[i]; rainPos[o+4] = ry[i]+0.4; rainPos[o+5] = rz[i];
  }
  rainGeo.attributes.position.needsUpdate = true;
}
function stepRain(dt){
  var cover = R.openT > 0.85;
  for (var i=0;i<NR;i++){
    ry[i] -= 14*dt;
    var under = cover && (rx[i]*rx[i] + rz[i]*rz[i] < 2.1) && ry[i] < 2.75;
    if (ry[i] < 0 || under) ry[i] = 6 + Math.random();
  }
  writeRain();
}
writeRain();

/* materials */
function cellTexture(){
  var c = document.createElement('canvas'); c.width = c.height = 256;
  var g = c.getContext('2d');
  g.fillStyle = '#8ea3cf'; g.fillRect(0,0,256,256);
  var n = 4, cs = 256/n;
  for (var i=0;i<n;i++) for (var j=0;j<n;j++){
    var gr = g.createLinearGradient(i*cs, j*cs, (i+1)*cs, (j+1)*cs);
    gr.addColorStop(0, '#1b3f96'); gr.addColorStop(1, '#0b1f56');
    g.fillStyle = gr; g.fillRect(i*cs+3, j*cs+3, cs-6, cs-6);
    g.fillStyle = 'rgba(190,205,235,.5)';
    g.fillRect(i*cs + cs/3 - 0.75, j*cs+3, 1.5, cs-6);
    g.fillRect(i*cs + 2*cs/3 - 0.75, j*cs+3, 1.5, cs-6);
  }
  var t = new THREE.CanvasTexture(c);
  t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(2,2); t.anisotropy = 4;
  return t;
}
var panelMat = new THREE.MeshStandardMaterial({ map:cellTexture(), metalness:0.45, roughness:0.35 });
var frameMat = new THREE.MeshStandardMaterial({ color:0xaab4bd, metalness:0.8, roughness:0.35 });
var dustMat = new THREE.MeshLambertMaterial({ color:0xc9a366, transparent:true, opacity:0, depthWrite:false, polygonOffset:true, polygonOffsetFactor:-1, polygonOffsetUnits:-1 });
var mMetal = new THREE.MeshStandardMaterial({ color:0xb9c2c9, metalness:0.7, roughness:0.4 });
var mDark = new THREE.MeshStandardMaterial({ color:0x2a3238, metalness:0.3, roughness:0.6 });
var mWhite = new THREE.MeshStandardMaterial({ color:0xe8edf0, metalness:0.1, roughness:0.6 });
var mCab = new THREE.MeshStandardMaterial({ color:0xdde4e8, metalness:0.3, roughness:0.55 });
var mAmber = new THREE.MeshStandardMaterial({ color:0xe08a00, metalness:0.2, roughness:0.6 });
var mBristle = new THREE.MeshStandardMaterial({ color:0x3a2a18, roughness:1 });
var mBlade = new THREE.MeshStandardMaterial({ color:0xd5dde2, metalness:0.2, roughness:0.5 });
var mFigure = new THREE.MeshStandardMaterial({ color:0x8a99a3, roughness:0.8 });
var ledMat = new THREE.MeshStandardMaterial({ color:0x2fbf71, emissive:0x2fbf71, emissiveIntensity:1, roughness:0.4 });
var portLed = new THREE.MeshStandardMaterial({ color:0x2fbf71, emissive:0x2fbf71, emissiveIntensity:1 });

function M(geo, mat){ var m = new THREE.Mesh(geo, mat); m.castShadow = true; m.receiveShadow = true; return m; }
function marker(parent, x, y, z){ var o = new THREE.Object3D(); o.position.set(x,y,z); parent.add(o); return o; }

/* base, cabinet, pole, LED, charging plate */
var base = M(new THREE.CylinderGeometry(0.8,0.85,0.1,48), mMetal); base.position.y = 0.05; scene.add(base);
var cabinet = M(new THREE.BoxGeometry(0.34,0.95,0.34), mCab); cabinet.position.y = 0.575; scene.add(cabinet);
var poleH = HUB_Y - 0.2;
var pole = M(new THREE.CylinderGeometry(0.055,0.065,poleH,24), mMetal); pole.position.y = 0.1 + poleH/2; scene.add(pole);
var joint = M(new THREE.SphereGeometry(0.085,20,14), mDark); joint.position.y = HUB_Y - 0.1; scene.add(joint);
var led = M(new THREE.CylinderGeometry(0.07,0.07,0.05,24), ledMat); led.position.y = 1.35; scene.add(led);
var plate = M(new THREE.BoxGeometry(0.2,0.14,0.02), mDark); plate.position.set(0,0.78,0.18); scene.add(plate);
[-0.045,0.045].forEach(function(px){ var p = M(new THREE.BoxGeometry(0.04,0.016,0.012), mWhite); p.position.set(px,0.795,0.195); scene.add(p); });
var pled = new THREE.Mesh(new THREE.BoxGeometry(0.03,0.012,0.008), portLed); pled.position.set(0,0.745,0.192); scene.add(pled);

/* person for scale */
(function(){
  var f = new THREE.Group();
  [-0.1,0.1].forEach(function(x){ var l = M(new THREE.CylinderGeometry(0.075,0.065,0.85,12), mFigure); l.position.set(x,0.425,0); f.add(l); });
  var torso = M(new THREE.BoxGeometry(0.42,0.6,0.22), mFigure); torso.position.y = 1.15; f.add(torso);
  var head = M(new THREE.SphereGeometry(0.11,16,12), mFigure); head.position.y = 1.58; f.add(head);
  f.position.set(1.0,0,1.7); scene.add(f);
})();

/* canopy hierarchy */
var swayGroup = new THREE.Group(); swayGroup.position.y = HUB_Y; scene.add(swayGroup);
var tiltGroup = new THREE.Group(); swayGroup.add(tiltGroup);

var shape = new THREE.Shape();
shape.moveTo(0,-hw(0)); shape.lineTo(L,-hw(L)); shape.lineTo(L,hw(L)); shape.lineTo(0,hw(0)); shape.closePath();
var wedgeGeo = new THREE.ExtrudeGeometry(shape, { depth:DEPTH, bevelEnabled:false });
wedgeGeo.rotateX(-Math.PI/2); wedgeGeo.translate(0,-DEPTH/2,0);
var dustGeo = new THREE.ShapeGeometry(shape);
dustGeo.rotateX(-Math.PI/2); dustGeo.translate(0, DEPTH/2 + 0.002, 0);
var ribGeo = new THREE.BoxGeometry(L, 0.03, 0.03);

var panels = [];
for (var i=0;i<NP;i++){
  var phi = i*2*Math.PI/NP;
  var arm = new THREE.Group(); arm.rotation.y = -phi;
  var hinge = new THREE.Group(); hinge.position.x = RH; arm.add(hinge);
  var slab = M(wedgeGeo, [panelMat, frameMat]); hinge.add(slab);
  var dm = new THREE.Mesh(dustGeo, dustMat); hinge.add(dm);
  var rib = M(ribGeo, mMetal); rib.position.set(L/2, -DEPTH/2 - 0.015, 0); hinge.add(rib);
  tiltGroup.add(arm);
  panels.push({ arm:arm, hinge:hinge });
}

/* hub, tracking drum, mast, sensors */
var hub = M(new THREE.CylinderGeometry(RH+0.03, RH+0.03, 0.16, 32), mDark); tiltGroup.add(hub);
var dome = M(new THREE.SphereGeometry(RH+0.03, 24, 12, 0, Math.PI*2, 0, Math.PI/2), mMetal); dome.scale.y = 0.5; dome.position.y = 0.08; tiltGroup.add(dome);
var drum = M(new THREE.CylinderGeometry(0.11,0.11,0.1,24), mMetal); drum.position.y = -0.1; tiltGroup.add(drum);
var mast = M(new THREE.CylinderGeometry(0.012,0.012,0.4,10), mMetal); mast.position.y = 0.34; tiltGroup.add(mast);
var cups = new THREE.Group(); cups.position.y = 0.54; tiltGroup.add(cups);
for (var k=0;k<3;k++){
  var ca = new THREE.Group(); ca.rotation.y = k*2*Math.PI/3;
  var bar = M(new THREE.BoxGeometry(0.1,0.01,0.01), mMetal); bar.position.x = 0.05; ca.add(bar);
  var cup = M(new THREE.SphereGeometry(0.026,12,8), mWhite); cup.position.x = 0.1; ca.add(cup);
  cups.add(ca);
}
var rainSensor = M(new THREE.BoxGeometry(0.13,0.01,0.07), new THREE.MeshStandardMaterial({ color:0x3a6a8a, roughness:0.5 })); rainSensor.position.set(0.07,0.30,0); tiltGroup.add(rainSensor);
var tempSensor = M(new THREE.CylinderGeometry(0.022,0.022,0.07,12), mWhite); tempSensor.position.set(-0.07,0.28,0); tiltGroup.add(tempSensor);

/* brush */
var brushArm = new THREE.Group(); tiltGroup.add(brushArm);
var brushHinge = new THREE.Group(); brushHinge.position.x = RH; brushArm.add(brushHinge);
var brushBar = M(new THREE.BoxGeometry(L,0.035,0.07), mAmber); brushBar.position.set(L/2, DEPTH/2 + 0.03, 0); brushHinge.add(brushBar);
var bristle = M(new THREE.BoxGeometry(L-0.1,0.02,0.05), mBristle); bristle.position.set(L/2, DEPTH/2 + 0.005, 0); brushHinge.add(bristle);

/* fans on struts around the pole */
var fanGroup = new THREE.Group(); fanGroup.position.y = HUB_Y - 0.55; scene.add(fanGroup);
var blades = [];
for (var f=0; f<4; f++){
  var unit = new THREE.Group(); unit.rotation.y = f*Math.PI/2 + Math.PI/4;
  var strut = M(new THREE.BoxGeometry(0.5,0.03,0.03), mMetal); strut.position.x = 0.27; unit.add(strut);
  var motor = M(new THREE.CylinderGeometry(0.04,0.04,0.07,16), mDark); motor.position.set(0.55,-0.03,0); unit.add(motor);
  var bl = new THREE.Group(); bl.position.set(0.55,-0.07,0);
  for (var b=0;b<3;b++){
    var pv = new THREE.Group(); pv.rotation.y = b*2*Math.PI/3;
    var blade = M(new THREE.BoxGeometry(0.2,0.006,0.05), mBlade); blade.position.x = 0.11; pv.add(blade); bl.add(pv);
  }
  unit.add(bl); blades.push(bl); fanGroup.add(unit);
}

/* sun disc & path */
var sunMesh = new THREE.Mesh(new THREE.SphereGeometry(0.32,24,16), new THREE.MeshBasicMaterial({ color:0xffc94d }));
scene.add(sunMesh);
var arc = null;
function buildArc(){
  if (arc){ scene.remove(arc); arc.geometry.dispose(); }
  var pts = [];
  for (var i=0;i<=48;i++) pts.push(sunVec(6 + i*0.25, EMAX[S.season]).multiplyScalar(9));
  arc = new THREE.Line(new THREE.BufferGeometry().setFromPoints(pts), new THREE.LineBasicMaterial({ color:0xe3a233, transparent:true, opacity:0.55 }));
  scene.add(arc);
}
buildArc();

/* ---------- component hotspots ---------- */
var PARTS = [
  { name:'الألواح الشمسية', text:'تحوّل ضوء الشمس إلى كهرباء تشغّل المراوح ومنافذ الشحن وأنظمة التحكم، ويُخزَّن الفائض في البطارية.', m: marker(panels[2].hinge, 0.9, DEPTH/2 + 0.02, 0) },
  { name:'رأس تتبع الشمس', text:'يغيّر ميل الألواح خلال اليوم لتبقى أقرب إلى مواجهة الشمس. في النموذج يتوقف الميل عند 25 درجة حفاظًا على ثبات الهيكل.', m: marker(tiltGroup, 0.13, -0.1, 0) },
  { name:'فرشاة التنظيف', text:'فرشاة جافة تمرّ على الألواح وتزيل الغبار والرمال دون ماء، وهذا مناسب لمحدودية الموارد المائية.', m: marker(brushHinge, L*0.72, 0.08, 0) },
  { name:'حساسات الرياح والمطر والحرارة', text:'عند ارتفاع الرياح أو هطول المطر تُغلق المظلة تلقائيًا، وعند ارتفاع الحرارة تعمل المراوح. يوجد تحكم يدوي احتياطي إذا تعطل أحد الحساسات.', m: marker(tiltGroup, 0, 0.58, 0) },
  { name:'المراوح', text:'تهوية وتبريد للمساحة المظللة، وتعمل من الكهرباء المخزنة أو المنتجة.', m: marker(blades[0], 0, 0.06, 0) },
  { name:'منافذ الشحن', text:'شحن الهواتف والأجهزة من كهرباء المظلة.', m: marker(scene, 0, 0.78, 0.2) },
  { name:'البطارية ونظام الإدارة', text:'تخزّن كهرباء النهار. يراقب النظام مستوى الشحن ودرجة الحرارة، ويفصل الأحمال عند الشحن الزائد أو التفريغ الكامل أو الحرارة العالية.', m: marker(scene, 0.2, 0.4, 0) }
];
var dotsEl = $('dots'), partsList = $('partsList'), partCap = $('partCap'), hint = $('hint'), activePart = -1;
PARTS.forEach(function(p, i){
  var d = document.createElement('button');
  d.type = 'button'; d.className = 'dot'; d.textContent = String(i+1); d.setAttribute('aria-label', p.name);
  d.addEventListener('click', function(){ setPart(i); });
  dotsEl.appendChild(d); p.dot = d;
  var li = document.createElement('li');
  var bt = document.createElement('button');
  bt.type = 'button'; bt.className = 'partbtn'; bt.setAttribute('aria-expanded','false');
  var nb = document.createElement('b'); nb.textContent = String(i+1);
  var ns = document.createElement('span'); ns.textContent = p.name;
  bt.appendChild(nb); bt.appendChild(ns);
  var ds = document.createElement('p'); ds.className = 'partdesc'; ds.hidden = true; ds.textContent = p.text;
  bt.addEventListener('click', function(){ setPart(i); });
  li.appendChild(bt); li.appendChild(ds); partsList.appendChild(li);
  p.btn = bt; p.desc = ds;
});
function setPart(i){
  activePart = (activePart === i) ? -1 : i;
  PARTS.forEach(function(p, j){
    var on = j === activePart;
    p.dot.classList.toggle('on', on);
    p.btn.setAttribute('aria-expanded', String(on));
    p.desc.hidden = !on;
  });
  if (activePart >= 0){
    partCap.innerHTML = '';
    var t = document.createElement('b'); t.textContent = PARTS[activePart].name;
    partCap.appendChild(t); partCap.appendChild(document.createTextNode(PARTS[activePart].text));
  }
  partCap.hidden = activePart < 0;
  hint.hidden = activePart >= 0;
}

/* ---------- theme ---------- */
function cssVar(n){ return getComputedStyle(document.documentElement).getPropertyValue(n).trim(); }
function applyTheme(){
  groundMat.color.set(cssVar('--ground') || '#d8cbae');
  rainMat.color.set(cssVar('--rain') || '#7aa0b8');
  var gc = new THREE.Color(cssVar('--grid') || '#bdaf8c');
  if (grid){ scene.remove(grid); grid.geometry.dispose(); grid.material.dispose(); }
  grid = new THREE.PolarGridHelper(5.1, 16, 6, 72, gc, gc);
  grid.position.y = 0.004; scene.add(grid);
  var hv = parseFloat(cssVar('--hemi')); hemi.intensity = isNaN(hv) ? 0.65 : hv;
}
applyTheme();
function themeSoon(){ setTimeout(applyTheme, 30); }
if (window.matchMedia) {
  var mq = matchMedia('(prefers-color-scheme: dark)');
  if (mq.addEventListener) mq.addEventListener('change', themeSoon);
}
new MutationObserver(themeSoon).observe(document.documentElement, { attributes:true, attributeFilter:['data-theme'] });

/* ---------- sizing ---------- */
var stageW = 1, stageH = 1, camFitted = false;
function resize(){
  var w = stage.clientWidth, h = stage.clientHeight;
  if (!w || !h) return;
  renderer.setSize(w, h, false);
  camera.aspect = w/h; camera.updateProjectionMatrix();
  stageW = w; stageH = h;
  if (!camFitted){
    camFitted = true;
    var hfov = 2*Math.atan(Math.tan(camera.fov*RAD/2)*camera.aspect);
    var dist = clamp(5.6/(2*Math.tan(hfov/2)), 8, 13.5);
    camera.position.set(0.58, 0.36, 0.72).normalize().multiplyScalar(dist).add(new THREE.Vector3(0,1.2,0));
    controls.update();
  }
}
if (window.ResizeObserver) new ResizeObserver(resize).observe(stage);
window.addEventListener('resize', resize);
resize();

/* ---------- controls wiring ---------- */
var hourEl = $('hour'), socEl = $('soc');
function bindSeg(id, cb){
  var el = $(id);
  el.addEventListener('click', function(e){
    var b = e.target.closest('button');
    if (b && el.contains(b)) cb(b.dataset.v);
  });
}
function setSeg(id, v){
  $(id).querySelectorAll('button').forEach(function(b){ b.setAttribute('aria-pressed', String(b.dataset.v === String(v))); });
}
function setPlaying(on){
  S.playing = on;
  $('icPlay').hidden = on; $('icPause').hidden = !on;
  $('play').setAttribute('aria-label', on ? 'إيقاف دورة اليوم' : 'تشغيل دورة اليوم');
}
$('play').addEventListener('click', function(){
  if (!S.playing && S.hour >= 17.95) S.hour = 6;
  setPlaying(!S.playing);
});
hourEl.addEventListener('input', function(){ S.hour = parseFloat(hourEl.value); setPlaying(false); });
bindSeg('seasonSeg', function(v){ S.season = v; setSeg('seasonSeg', v); buildArc(); chartKey = ''; });
bindSeg('openSeg', function(v){ S.openCmd = v === '1'; setSeg('openSeg', v); });
bindSeg('modeSeg', function(v){ S.mode = v; setSeg('modeSeg', v); });
$('trackSw').addEventListener('change', function(e){ S.tracking = e.target.checked; });
$('fanSw').addEventListener('change', function(e){ S.fansManual = e.target.checked; });
$('chargeSw').addEventListener('change', function(e){ S.charge = e.target.checked; });
$('rainSw').addEventListener('change', function(e){ S.rain = e.target.checked; rainLines.visible = S.rain; });
$('partsSw').addEventListener('change', function(e){ S.showParts = e.target.checked; });
$('wind').addEventListener('input', function(e){ S.wind = parseFloat(e.target.value); $('windOut').textContent = S.wind + ' كم/س'; });
$('temp').addEventListener('input', function(e){ S.temp = parseFloat(e.target.value); $('tempOut').textContent = S.temp + '°م'; });
$('dust').addEventListener('input', function(e){
  if (R.cleaning) cancelClean();
  S.dust = parseFloat(e.target.value)/100; $('dustOut').textContent = Math.round(S.dust*100) + '%';
});
socEl.addEventListener('input', function(){ S.soc = parseFloat(socEl.value)/100; });
$('cleanBtn').addEventListener('click', function(){
  if (R.cleaning || !R.targetOpen || R.openT < 0.95) return;
  R.cleaning = true; R.cleanP = 0; R.dust0 = S.dust;
});
function cancelClean(){ R.cleaning = false; brushArm.rotation.y = 0; }

/* ---------- chart ---------- */
var chartEl = $('chart'), chartKey = '', curve = [], chartGeo = null;
function renderChart(){
  var emax = EMAX[S.season], ymaxW = 0, Et = 0, Ef = 0;
  curve = [];
  for (var i=0;i<=48;i++){
    var h = 6 + i*0.25, sv = sunVec(h, emax);
    var pt = prodW(sv, tiltTarget(sv, true), 1, S.dust, S.rain);
    var pf = prodW(sv, IDENT, 1, S.dust, S.rain);
    curve.push({ h:h, pt:pt, pf:pf }); ymaxW = Math.max(ymaxW, pt, pf);
    if (i > 0){ Et += (pt + curve[i-1].pt)/2*0.25/1000; Ef += (pf + curve[i-1].pf)/2*0.25/1000; }
  }
  var ymax = Math.max(0.5, Math.ceil(ymaxW/500)*0.5);
  var W = 340, H = 170, ml = 38, mr = 10, mt = 12, mb = 26;
  var X = function(h){ return ml + (h-6)/12*(W-ml-mr); };
  var Y = function(kw){ return H - mb - kw/ymax*(H-mt-mb); };
  var dT = '', dF = '';
  curve.forEach(function(c, i){
    dT += (i ? 'L' : 'M') + X(c.h).toFixed(1) + ' ' + Y(c.pt/1000).toFixed(1);
    dF += (i ? 'L' : 'M') + X(c.h).toFixed(1) + ' ' + Y(c.pf/1000).toFixed(1);
  });
  var area = dT + 'L' + X(18).toFixed(1) + ' ' + Y(0).toFixed(1) + 'L' + X(6).toFixed(1) + ' ' + Y(0).toFixed(1) + 'Z';
  var s = '<svg viewBox="0 0 ' + W + ' ' + H + '" xmlns="http://www.w3.org/2000/svg">';
  [0, ymax/2, ymax].forEach(function(v){
    s += '<line class="gl" x1="' + ml + '" x2="' + (W-mr) + '" y1="' + Y(v).toFixed(1) + '" y2="' + Y(v).toFixed(1) + '"/>';
    s += '<text x="' + (ml-6) + '" y="' + (Y(v)+4).toFixed(1) + '" text-anchor="end">' + v.toFixed(1) + '</text>';
  });
  s += '<text x="' + (ml-6) + '" y="8" text-anchor="end">كيلوواط</text>';
  [[6,'6 ص'],[9,'9 ص'],[12,'12 م'],[15,'3 م'],[18,'6 م']].forEach(function(t){
    s += '<text x="' + X(t[0]).toFixed(1) + '" y="' + (H-8) + '" text-anchor="middle">' + t[1] + '</text>';
  });
  s += '<path class="ar" d="' + area + '"/><path class="lf" d="' + dF + '"/><path class="lt" d="' + dT + '"/>';
  s += '<line class="cur" id="cLine" x1="0" x2="0" y1="' + mt + '" y2="' + (H-mb) + '"/><circle class="cd" id="cDot" r="4.5" cx="0" cy="0"/></svg>';
  chartEl.innerHTML = s;
  chartGeo = { X:X, Y:Y, line:$('cLine'), dot:$('cDot') };
  var g = Ef > 0.05 ? Math.round((Et/Ef - 1)*100) : 0;
  $('energy').textContent = 'إنتاج اليوم التقديري ' + Et.toFixed(1) + ' كيلوواط ساعة مع التتبع، مقابل ' + Ef.toFixed(1) + ' بألواح ثابتة' + (g > 0 ? ' (زيادة نحو ' + g + '%)' : '') + '. يفترض المنحنى بقاء المظلة مفتوحة طوال النهار.';
}
function moveCursor(){
  if (!chartGeo || !curve.length) return;
  var t = clamp((S.hour-6)/0.25, 0, 47.999), i = Math.floor(t), f = t - i;
  var v = lerp(curve[i].pt, curve[i+1].pt, f)/1000;
  var x = chartGeo.X(S.hour).toFixed(1);
  chartGeo.line.setAttribute('x1', x); chartGeo.line.setAttribute('x2', x);
  chartGeo.dot.setAttribute('cx', x); chartGeo.dot.setAttribute('cy', chartGeo.Y(v).toFixed(1));
}

/* ---------- UI ---------- */
function hourLabel(h){
  var hh = Math.floor(h), mm = Math.floor((h-hh)*60 + 1e-6), h12 = hh%12 === 0 ? 12 : hh%12;
  return h12 + ':' + String(mm).padStart(2,'0') + ' ' + (hh < 12 ? 'ص' : 'م');
}
var BMS_TXT = { ok:'طبيعي', full:'ممتلئة، توقف الشحن', low:'حماية التفريغ: فُصلت المراوح والشحن', temp:'حماية حرارية: فُصلت الأحمال' };
function updateUI(){
  if (document.activeElement !== hourEl) hourEl.value = S.hour;
  if (document.activeElement !== socEl) socEl.value = Math.round(S.soc*100);
  $('hourOut').textContent = hourLabel(S.hour);
  $('socOut').textContent = Math.round(S.soc*100) + '%';
  if (!document.activeElement || document.activeElement.id !== 'dust') $('dust').value = Math.round(S.dust*100);
  $('dustOut').textContent = Math.round(S.dust*100) + '%';
  $('rP').textContent = fmt(R.P);
  $('rPs').textContent = S.rain ? 'مطر: إشعاع منخفض' : (R.P < 1 ? 'لا إنتاج الآن' : 'تقديري');
  $('rB').textContent = Math.round(S.soc*100);
  var bar = $('rBar'); bar.style.width = Math.round(S.soc*100) + '%';
  bar.style.background = (R.bms === 'low' || R.bms === 'temp') ? 'var(--alert)' : 'var(--ok)';
  $('rBms').textContent = BMS_TXT[R.bms];
  var gainOk = S.tracking && R.openT > 0.95 && R.Pfix > 20;
  $('rG').textContent = gainOk ? '+' + Math.max(0, Math.round((R.P/R.Pfix - 1)*100)) + '%' : '—';
  $('rGs').textContent = !S.tracking ? 'التتبع متوقف' : (R.Pfix > 20 ? 'مقارنة بألواح ثابتة' : 'لا إنتاج للمقارنة');

  var unsafe = S.rain || S.wind >= WIND_LIMIT, lvl = 'ok', txt;
  if (R.autoClosed){
    lvl = 'alert';
    txt = 'أُغلقت تلقائيًا بسبب ' + ((S.rain && S.wind >= WIND_LIMIT) ? 'المطر والرياح' : (S.rain ? 'المطر' : 'الرياح'));
  } else if (R.openT < 0.02){ lvl = 'warn'; txt = 'مغلقة'; }
  else if (R.openT > 0.98){
    if (S.mode === 'manual' && unsafe){ lvl = 'warn'; txt = 'مفتوحة في ظروف غير آمنة (تحكم يدوي)'; }
    else txt = 'مفتوحة' + (S.tracking ? ' · تتبع الشمس' : '');
  } else { lvl = 'warn'; txt = R.targetOpen ? 'جارٍ الفتح…' : 'جارٍ الإغلاق…'; }
  $('chip').dataset.level = lvl; $('chipTxt').textContent = txt;

  $('modeHint').textContent = S.mode === 'auto'
    ? 'الحساسات تتحكم: تُغلق المظلة عند الرياح أو المطر، وتعمل المراوح عند الحرارة.'
    : 'تحكم يدوي احتياطي: لن تُغلق المظلة تلقائيًا، والمراوح بيدك.';
  $('windHint').textContent = (S.wind >= WIND_LIMIT ? 'تجاوزت الرياح حد الإغلاق: ' : 'حد الإغلاق التلقائي: ') + WIND_LIMIT + ' كم/س';
  var fs = $('fanSw');
  if (S.mode === 'auto'){ fs.disabled = true; fs.checked = R.fansOn; $('fanHint').textContent = 'تتحكم بها حساسات الحرارة (من ' + TEMP_FAN + '°م)'; }
  else { fs.disabled = false; fs.checked = S.fansManual; $('fanHint').textContent = ''; }
  var cb = $('cleanBtn');
  cb.disabled = R.cleaning || !(R.targetOpen && R.openT > 0.95);
  $('cleanTxt').textContent = R.cleaning ? 'جارٍ التنظيف… ' + Math.round(R.cleanP*100) + '%' : 'تنظيف الألواح بالفرشاة';

  var key = S.season + '|' + Math.round(S.dust*50) + '|' + S.rain;
  if (key !== chartKey){ chartKey = key; renderChart(); }
  moveCursor();
}

/* ---------- main update ---------- */
var tmpV = new THREE.Vector3();
function update(dt, t){
  if (S.playing){ S.hour += DAY_SPEED*dt; if (S.hour >= 18){ S.hour = 6; } }
  var sv = sunVec(S.hour, EMAX[S.season]);
  sunMesh.position.copy(sv).multiplyScalar(9); sunMesh.visible = sv.y > 0.01;
  sun.position.copy(sv).multiplyScalar(14);
  var kk = ease(clamp(sv.y*2.6, 0, 1));
  sun.intensity = 1.25*kk*(S.rain ? 0.3 : 1);
  sun.color.setRGB(1, lerp(0.70,0.97,kk), lerp(0.45,0.90,kk));

  var unsafe = S.rain || S.wind >= WIND_LIMIT;
  R.autoClosed = S.mode === 'auto' && S.openCmd && unsafe;
  R.targetOpen = S.openCmd && !(S.mode === 'auto' && unsafe);
  var step = dt/1.7;
  R.openT = clamp(R.openT + (R.targetOpen ? step : -step), 0, 1);
  var e = ease(R.openT), d = lerp(D_CLOSED, D_OPEN, e), ws = lerp(W_CLOSED, 1, e);
  panels.forEach(function(p){ p.hinge.rotation.z = -d; p.hinge.scale.z = ws; });
  brushHinge.rotation.z = -d;
  if (R.cleaning && !R.targetOpen) cancelClean();

  var battTemp = S.temp + 6;
  if (battTemp >= 50) R.bms = 'temp';
  else if (S.soc <= 0.1) R.bms = 'low';
  else if (S.soc >= 0.999) R.bms = 'full';
  else R.bms = 'ok';
  var loadsOk = R.bms !== 'low' && R.bms !== 'temp';
  R.fansOn = R.openT > 0.6 && loadsOk && (S.mode === 'auto' ? S.temp >= TEMP_FAN : S.fansManual);
  R.chargeOn = S.charge && loadsOk;
  R.load = LOAD_BASE + (R.fansOn ? LOAD_FAN : 0) + (R.chargeOn ? LOAD_CHARGE : 0);

  var trackOn = S.tracking && R.targetOpen && R.openT > 0.3;
  tiltGroup.quaternion.slerp(tiltTarget(sv, trackOn), 1 - Math.exp(-dt*2.2));
  R.P = prodW(sv, tiltGroup.quaternion, R.openT, S.dust, S.rain);
  R.Pfix = prodW(sv, IDENT, R.openT, S.dust, S.rain);

  if (S.playing){
    var net = R.P - R.load;
    if (R.bms === 'temp') net = 0;
    if (R.bms === 'full' && net > 0) net = 0;
    if (R.bms === 'low' && net < 0) net = 0;
    S.soc = clamp(S.soc + net*(DAY_SPEED*dt)/BATT_WH, 0, 1);
  }

  /* cleaning */
  if (R.cleaning){
    R.cleanP = Math.min(1, R.cleanP + dt/6);
    brushArm.rotation.y = -R.cleanP*Math.PI*2;
    S.dust = R.dust0*(1 - R.cleanP);
    if (R.cleanP >= 1){ R.cleaning = false; brushArm.rotation.y = 0; S.dust = 0; }
  }
  brushArm.visible = R.openT > 0.6;
  dustMat.opacity = S.dust*0.62;

  /* fans */
  R.fanW += ((R.fansOn ? 20 : 0) - R.fanW)*(1 - Math.exp(-dt*3));
  blades.forEach(function(b){ b.rotation.y += R.fanW*dt; });
  var fsc = ease((R.openT - 0.55)/0.45);
  fanGroup.scale.set(Math.max(fsc, 0.001), 1, Math.max(fsc, 0.001)); fanGroup.visible = fsc > 0.01;

  /* wind */
  var amp = reduceMotion ? 0 : clamp(S.wind/70, 0, 1)*0.04*R.openT;
  swayGroup.rotation.x = amp*Math.sin(t*1.9);
  swayGroup.rotation.z = amp*Math.sin(t*1.3 + 1);
  cups.rotation.y += S.wind*0.35*dt;

  /* LED status ring */
  var col = 0x2fbf71;
  if (R.autoClosed || R.bms === 'temp') col = 0xe0453a;
  else if (R.bms === 'low' || R.bms === 'full' || S.wind >= WIND_LIMIT*0.75 || (S.mode === 'manual' && unsafe)) col = 0xf0a21a;
  else if (!R.targetOpen) col = 0x7e93a3;
  ledMat.color.setHex(col); ledMat.emissive.setHex(col);
  portLed.emissive.setHex(R.chargeOn ? 0x2fbf71 : 0x3a4650); portLed.color.setHex(R.chargeOn ? 0x2fbf71 : 0x3a4650);

  if (S.rain) stepRain(dt);
}
function updateDots(){
  PARTS.forEach(function(p){
    p.m.getWorldPosition(tmpV); tmpV.project(camera);
    var vis = S.showParts && tmpV.z < 1;
    if (p.dot.hidden === vis) p.dot.hidden = !vis;
    if (vis) p.dot.style.transform = 'translate(' + ((tmpV.x*0.5 + 0.5)*stageW).toFixed(1) + 'px,' + ((-tmpV.y*0.5 + 0.5)*stageH).toFixed(1) + 'px)';
  });
}

var last = performance.now(), uiAcc = 1;
function frame(now){
  requestAnimationFrame(frame);
  var dt = Math.min(0.05, (now - last)/1000); last = now;
  update(dt, now/1000);
  controls.update();
  renderer.render(scene, camera);
  updateDots();
  uiAcc += dt;
  if (uiAcc > 0.12){ uiAcc = 0; updateUI(); }
}
setPart(-1);
renderChart();
updateUI();
requestAnimationFrame(frame);
})();
</script>
</body>
</html>
