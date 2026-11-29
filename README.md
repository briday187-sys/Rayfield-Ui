<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>PEX — RAYFIELD UI ACADEMY</title>
<style>
:root{--bg:#08090D;--bg2:#10121A;--card:#151824;--text:#F1F3FA;--muted:#8B90A3;--border:rgba(255,255,255,.1);--purple:#A855F7;--blue:#3B82F6;--cyan:#22D3EE;--ok:#34D399;--r:16px;--ease:cubic-bezier(.22,.61,.36,1);color-scheme:dark}
[data-theme=light]{--bg:#F5F6FB;--bg2:#FFFFFF;--card:#FFFFFF;--text:#14161F;--muted:#5C6070;--border:rgba(0,0,0,.09);color-scheme:light}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;height:100%}
body{font-family:"Segoe UI",Tahoma,"Noto Sans Thai",sans-serif;background:var(--bg);color:var(--text);min-height:100%;overflow-x:hidden;-webkit-font-smoothing:antialiased}
body::before{content:"";position:fixed;inset:-20%;background:radial-gradient(circle at 20% 20%,rgba(168,85,247,.18),transparent 40%),radial-gradient(circle at 80% 30%,rgba(59,130,246,.15),transparent 40%);z-index:-1;animation:drift 22s ease-in-out infinite alternate}
@keyframes drift{to{transform:translate3d(3%,2%,0) scale(1.05)}}
a{color:inherit;text-decoration:none}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;border:none;background:none}
button:focus-visible,a:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--cyan);outline-offset:2px}

/* Navbar */
.nav{position:sticky;top:0;z-index:50;display:flex;align-items:center;gap:12px;padding:12px 20px;background:color-mix(in srgb,var(--bg) 70%,transparent);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);border-bottom:1px solid var(--border)}
.logo{font-weight:800;letter-spacing:.5px;background:linear-gradient(90deg,var(--purple),var(--cyan));-webkit-background-clip:text;background-clip:text;color:transparent;white-space:nowrap}
.burger{display:none;width:40px;height:40px;border-radius:10px;border:1px solid var(--border);align-items:center;justify-content:center}
.searchbtn{margin-left:auto;display:flex;align-items:center;gap:8px;padding:8px 14px;border-radius:12px;border:1px solid var(--border);background:var(--card);color:var(--muted);transition:transform .2s var(--ease),border-color .2s}
.searchbtn:hover{transform:translateY(-1px);border-color:var(--purple)}
.kbd{font-size:11px;padding:2px 6px;border-radius:6px;border:1px solid var(--border)}
.iconbtn{width:40px;height:40px;border-radius:12px;border:1px solid var(--border);background:var(--card);display:flex;align-items:center;justify-content:center;transition:transform .15s var(--ease)}
.iconbtn:hover{transform:scale(1.06)}
.iconbtn:active{transform:scale(.95)}

/* Layout */
.shell{display:grid;grid-template-columns:240px 1fr;min-height:calc(100vh - 61px)}
.side{position:sticky;top:61px;height:calc(100vh - 61px);padding:16px 12px;border-right:1px solid var(--border);background:color-mix(in srgb,var(--bg2) 80%,transparent);transition:width .3s var(--ease),transform .3s var(--ease);overflow-y:auto}
.side.collapsed{width:72px}
.side.collapsed .lbl,.side.collapsed .grp{display:none}
.navlink{display:flex;align-items:center;gap:12px;padding:10px 12px;border-radius:12px;color:var(--muted);transition:background .2s,color .2s,transform .2s var(--ease);width:100%;text-align:left;white-space:nowrap}
.navlink:hover{background:var(--card);color:var(--text);transform:translateX(3px)}
.navlink.active{background:linear-gradient(90deg,rgba(168,85,247,.25),rgba(59,130,246,.15));color:var(--text);box-shadow:inset 3px 0 0 var(--purple)}
.navlink svg{flex-shrink:0;transition:transform .3s var(--ease)}
.navlink:hover svg{transform:rotate(-8deg) scale(1.1)}
.grp{font-size:11px;text-transform:uppercase;letter-spacing:1px;color:var(--muted);padding:14px 12px 6px}
.collapse-btn{margin:8px 0 0;width:100%;justify-content:center}
main{padding:28px clamp(16px,4vw,48px);min-width:0;animation:pageIn .4s var(--ease)}
@keyframes pageIn{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
.scrim{display:none}

/* Components */
.card{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:20px;transition:transform .25s var(--ease),box-shadow .25s var(--ease),border-color .25s;box-shadow:0 4px 18px rgba(0,0,0,.18)}
.card.hover:hover{transform:translateY(-4px);box-shadow:0 14px 32px rgba(124,58,237,.18);border-color:rgba(168,85,247,.45)}
.grid{display:grid;gap:16px;grid-template-columns:repeat(auto-fill,minmax(230px,1fr))}
h1{font-size:clamp(28px,4vw,40px);font-weight:800;letter-spacing:-.5px}
h2{font-size:22px;font-weight:700;margin-bottom:8px}
h3{font-size:17px;font-weight:600;margin:18px 0 8px}
p,li{color:var(--muted);line-height:1.7}
.sub{color:var(--muted);margin:8px 0 22px}
.btn{display:inline-flex;align-items:center;gap:8px;padding:11px 18px;border-radius:12px;font-weight:600;transition:transform .15s var(--ease),box-shadow .2s,background .2s,opacity .2s}
.btn:hover{transform:translateY(-2px)}
.btn:active{transform:scale(.97)}
.btn-primary{background:linear-gradient(135deg,var(--purple),var(--blue));color:#fff;box-shadow:0 8px 22px rgba(124,58,237,.35)}
.btn-ghost{border:1px solid var(--border);background:var(--card)}
.btn:disabled{opacity:.4;pointer-events:none}
.btn.done{background:var(--ok);color:#06140E}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.badge{display:inline-block;font-size:12px;padding:3px 10px;border-radius:999px;border:1px solid var(--border);color:var(--muted)}
.badge.ok{color:var(--ok);border-color:rgba(52,211,153,.4)}
.hero{position:relative;overflow:hidden;padding:56px 28px;border-radius:24px;border:1px solid var(--border);background:linear-gradient(135deg,rgba(168,85,247,.12),rgba(34,211,238,.06));margin-bottom:24px}
.hero::after{content:"";position:absolute;width:420px;height:420px;border-radius:50%;background:radial-gradient(circle,rgba(168,85,247,.35),transparent 65%);top:-140px;right:-100px;animation:pulse 8s ease-in-out infinite}
@keyframes pulse{50%{transform:scale(1.15) translate(-20px,20px);opacity:.7}}
.hero h1{background:linear-gradient(90deg,#fff,var(--cyan),var(--purple));-webkit-background-clip:text;background-clip:text;color:transparent}
.progress{height:10px;border-radius:999px;background:var(--bg2);border:1px solid var(--border);overflow:hidden}
.progress>div{height:100%;width:0;background:linear-gradient(90deg,var(--purple),var(--cyan));border-radius:999px;transition:width .6s var(--ease)}
.skel{background:linear-gradient(90deg,var(--card),var(--bg2),var(--card));background-size:200% 100%;animation:shim 1.4s linear infinite;border-radius:12px;height:90px}
@keyframes shim{to{background-position:-200% 0}}
.lesson-row{display:flex;align-items:center;gap:14px;padding:14px 16px;border-radius:14px;border:1px solid var(--border);background:var(--card);transition:transform .2s var(--ease),border-color .2s}
.lesson-row:hover{transform:translateX(4px);border-color:rgba(168,85,247,.5)}
.num{width:38px;height:38px;border-radius:12px;display:flex;align-items:center;justify-content:center;background:var(--bg2);font-weight:700;flex-shrink:0}
.num.ok{background:rgba(52,211,153,.18);color:var(--ok)}
.stack{display:flex;flex-direction:column;gap:10px}
.section{margin-top:28px}

/* Code editor */
.editor{border-radius:14px;overflow:hidden;border:1px solid var(--border);background:#0B0D14;position:relative;color:#E6E8F0}
.editor-bar{display:flex;align-items:center;gap:8px;padding:8px 12px;background:#131622;border-bottom:1px solid var(--border);flex-wrap:wrap}
.editor-bar .dot{width:10px;height:10px;border-radius:50%}
.editor-bar .spacer{flex:1}
.ed-btn{font-size:13px;padding:6px 10px;border-radius:8px;color:#C9CEE0;border:1px solid var(--border);transition:background .2s,transform .15s var(--ease)}
.ed-btn:hover{background:#1C2030}
.ed-btn:active{transform:scale(.95)}
.code-wrap{display:flex;max-height:420px;overflow:auto;scrollbar-width:thin;scrollbar-color:#2A2F45 transparent}
.gutter{padding:14px 10px;text-align:right;color:#4B5168;font:13px/1.6 Consolas,"Cascadia Code",monospace;user-select:none;background:#0E1019;border-right:1px solid #1B1F30;white-space:pre}
pre.code{padding:14px 16px;font:13px/1.6 Consolas,"Cascadia Code",monospace;white-space:pre;margin:0;flex:1;min-width:0}
.tk-kw{color:#C792EA}.tk-fn{color:#82AAFF}.tk-str{color:#C3E88D}.tk-num{color:#F78C6C}.tk-cm{color:#5C6480;font-style:italic}.tk-var{color:#89DDFF}
.editor.expanded{position:fixed;inset:12px;z-index:90;max-height:none}
.editor.expanded .code-wrap{max-height:none;height:calc(100% - 50px)}
.copied{animation:copyPop .45s var(--ease)}
@keyframes copyPop{0%{transform:scale(1)}40%{transform:scale(1.06);box-shadow:0 0 0 6px rgba(52,211,153,.25)}100%{transform:scale(1)}}
textarea.ed{width:100%;min-height:320px;resize:vertical;background:#0B0D14;color:#E6E8F0;border:none;padding:14px 16px;font:13px/1.6 Consolas,"Cascadia Code",monospace;outline:none;tab-size:4}

/* Lesson */
.lesson-grid{display:grid;gap:20px}
.steps{padding-left:22px}
.steps li{margin:6px 0}
.warn{border-left:3px solid #F59E0B;padding:10px 14px;background:rgba(245,158,11,.08);border-radius:10px;margin:8px 0;color:var(--text)}
.explain{display:grid;gap:10px}
.explain div{padding:12px 14px;border-radius:12px;background:var(--bg2);border:1px solid var(--border)}
.explain code{color:var(--cyan);font-family:Consolas,monospace}
.pager{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-top:8px}

/* Overlay / modal / dropdown */
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.55);backdrop-filter:blur(6px);display:flex;align-items:flex-start;justify-content:center;padding:10vh 16px 16px;z-index:100;opacity:0;pointer-events:none;transition:opacity .3s var(--ease)}
.overlay.show{opacity:1;pointer-events:auto}
.modal{width:min(640px,100%);background:var(--card);border:1px solid var(--border);border-radius:18px;overflow:hidden;transform:scale(.96) translateY(-8px);opacity:0;transition:transform .3s var(--ease),opacity .3s var(--ease);box-shadow:0 30px 60px rgba(0,0,0,.4)}
.overlay.show .modal{transform:none;opacity:1}
.modal input{width:100%;padding:16px 18px;background:transparent;border:none;border-bottom:1px solid var(--border);font-size:16px;outline:none}
.res{display:block;padding:12px 18px;border-radius:10px;margin:4px 8px;transition:background .15s}
.res:hover,.res.sel{background:var(--bg2)}
.res small{display:block;color:var(--muted);margin-top:2px}
mark{background:rgba(34,211,238,.25);color:inherit;border-radius:4px;padding:0 2px}
.dd{position:relative;display:inline-block}
.menu{position:absolute;top:calc(100% + 6px);right:0;min-width:160px;background:var(--card);border:1px solid var(--border);border-radius:12px;padding:6px;box-shadow:0 14px 30px rgba(0,0,0,.3);opacity:0;transform:translateY(-6px) scale(.98);pointer-events:none;transition:opacity .22s var(--ease),transform .22s var(--ease)}
.menu.show{opacity:1;transform:none;pointer-events:auto}
.menu button{display:block;width:100%;text-align:left;padding:8px 10px;border-radius:8px}
.menu button:hover{background:var(--bg2)}

/* Toggle switch */
.switch{position:relative;width:46px;height:26px;flex-shrink:0}
.switch input{opacity:0;width:0;height:0}
.switch span{position:absolute;inset:0;background:var(--bg2);border:1px solid var(--border);border-radius:999px;transition:background .25s var(--ease)}
.switch span::after{content:"";position:absolute;width:20px;height:20px;left:2px;top:2px;background:#fff;border-radius:50%;transition:transform .25s var(--ease)}
.switch input:checked+span{background:linear-gradient(90deg,var(--purple),var(--blue))}
.switch input:checked+span::after{transform:translateX(20px)}
.setting{display:flex;justify-content:space-between;align-items:center;gap:16px;padding:14px 0;border-bottom:1px solid var(--border)}
select.sel-ctl,input.txt{background:var(--bg2);border:1px solid var(--border);border-radius:10px;padding:8px 10px}

.toast{position:fixed;bottom:20px;left:50%;transform:translate(-50%,20px);background:var(--card);border:1px solid var(--border);padding:12px 18px;border-radius:12px;opacity:0;transition:transform .3s var(--ease),opacity .3s var(--ease);z-index:120;pointer-events:none}
.toast.show{opacity:1;transform:translate(-50%,0)}

footer{margin-top:40px;padding:20px 0;border-top:1px solid var(--border);color:var(--muted);font-size:13px}

.pexfoot{padding:22px clamp(16px,4vw,48px);border-top:1px solid var(--border);text-align:center;font-size:13px;color:var(--muted);margin-top:24px}
.pex-credit{color:#fff;font-weight:600;letter-spacing:.5px}
.pex-credit b{color:#C084FC;text-shadow:0 0 8px rgba(168,85,247,.8),0 0 18px rgba(168,85,247,.4)}
#welcome{position:fixed;inset:0;height:100vh;background:#000;z-index:200;display:flex;align-items:center;justify-content:center;overflow:hidden;transition:opacity .6s var(--ease),visibility .6s}
#welcome.out{opacity:0;visibility:hidden}
#welcome .wgrad{position:absolute;inset:0;background:linear-gradient(135deg,rgba(124,58,237,.14),transparent 45%,rgba(59,130,246,.12))}
#welcome .wglow{position:absolute;width:70vmin;height:70vmin;border-radius:50%;background:radial-gradient(circle,rgba(168,85,247,.38),rgba(59,130,246,.15) 45%,transparent 70%);filter:blur(10px);animation:wbreath 6s ease-in-out infinite}
@keyframes wbreath{0%,100%{transform:scale(.92);opacity:.6}50%{transform:scale(1.06);opacity:1}}
#welcome .wp{position:absolute;border-radius:50%;background:#C4B5FD;box-shadow:0 0 8px #A855F7;opacity:.5;animation:wfloat linear infinite}
@keyframes wfloat{from{transform:translateY(0)}to{transform:translateY(-120vh)}}
#welcome .wc{position:relative;text-align:center;padding:20px;display:flex;flex-direction:column;align-items:center;gap:14px}
#welcome .wlogo{font-size:14px;letter-spacing:6px;color:#fff;opacity:0;animation:fadeUp .9s var(--ease) .2s forwards}
#welcome h1{font-size:clamp(26px,5vw,52px);color:#fff;opacity:0;animation:fadeUp .9s var(--ease) .8s forwards;text-shadow:0 0 22px rgba(168,85,247,.5)}
#welcome .wsub{color:#A1A6B8;opacity:0;animation:fadeUp .9s var(--ease) 1.4s forwards;max-width:460px}
#welcome .wtag{color:#C4B5FD;letter-spacing:2px;font-size:14px;opacity:0;animation:fadeUp .9s var(--ease) 1.6s forwards}
#welcome .wby{font-size:14px;opacity:0;animation:fadeUp .9s var(--ease) 1.9s forwards}
#welcome .wbtn{margin-top:14px;opacity:0;animation:fadeUp .9s var(--ease) 2.4s forwards;position:relative;overflow:hidden;padding:14px 34px;border-radius:14px;border:1px solid #A855F7;color:#fff;font-weight:700;letter-spacing:2px;background:rgba(168,85,247,.12);box-shadow:0 0 18px rgba(168,85,247,.45),inset 0 0 12px rgba(168,85,247,.25);transition:transform .2s var(--ease),box-shadow .3s}
#welcome .wbtn:hover{transform:scale(1.06);box-shadow:0 0 30px rgba(168,85,247,.7)}
#welcome .wbtn:active{transform:scale(.97)}
#welcome .wskip{position:absolute;bottom:22px;right:22px;font-size:13px;color:#8B90A3;opacity:0;animation:fadeUp .6s ease 1.2s forwards;padding:6px 10px}
#welcome .wskip:hover{color:#fff}
#welcome.instant *{animation:none!important;opacity:1!important}
body.reduce-motion #welcome *{animation:none!important;opacity:1!important}
.ripple{position:absolute;border-radius:50%;background:rgba(255,255,255,.45);transform:scale(0);animation:rip .6s ease-out forwards;pointer-events:none}
@keyframes rip{to{transform:scale(4);opacity:0}}
@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
/* Responsive */
@media (max-width:900px){
  .shell{grid-template-columns:1fr}
  .burger{display:flex}
  .side{position:fixed;top:0;left:0;height:100%;width:270px;z-index:60;transform:translateX(-105%);box-shadow:0 0 40px rgba(0,0,0,.5);padding-top:76px}
  .side.open{transform:none}
  .side.collapsed{width:270px}
  .side.collapsed .lbl,.side.collapsed .grp{display:revert}
  .collapse-btn{display:none}
  .scrim{display:block;position:fixed;inset:0;background:rgba(0,0,0,.45);opacity:0;pointer-events:none;transition:opacity .3s var(--ease);z-index:55}
  .scrim.show{opacity:1;pointer-events:auto}
  .searchbtn .lbl2,.searchbtn .kbd{display:none}
}
@media (max-width:560px){
  .navlink{padding:12px}
  .btn{width:100%;justify-content:center}
  .row .btn{width:auto}
  .hero{padding:36px 20px}
  .logo{font-size:14px}
  .nav .sub-brand{display:none}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important;scroll-behavior:auto!important}
}
body.reduce-motion *,body.reduce-motion *::before,body.reduce-motion *::after{animation:none!important;transition:none!important}
body.no-anim *{transition:none!important;animation:none!important}
body.fs-small{font-size:14px}body.fs-large{font-size:17px}
</style>
</head>
<body>

<header class="nav">
  <button class="burger" id="burger" aria-label="เมนู"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 6h18M3 12h18M3 18h18"/></svg></button>
  <a href="#/" class="logo">PEX — RAYFIELD UI <span class="sub-brand">ACADEMY</span></a>
  <button class="searchbtn" id="openSearch" aria-label="ค้นหา">🔍 <span class="lbl2">ค้นหา</span> <span class="kbd">Ctrl K</span></button>
  <button class="iconbtn" id="themeBtn" aria-label="สลับธีม" title="สลับธีม">🌓</button>
</header>

<div class="scrim" id="scrim"></div>
<div class="shell">
  <aside class="side" id="side">
    <nav id="sideNav"></nav>
    <button class="btn btn-ghost collapse-btn" id="collapseBtn" title="ย่อ/ขยาย">⇤</button>
  </aside>
  <main id="app"></main>
</div>

<footer class="pexfoot"><span class="pex-credit">Website Developed by <b>PEX</b></span><br>PEX — RAYFIELD UI ACADEMY · เนื้อหาอ้างอิง API ของ Rayfield ตรวจสอบกับเอกสารทางการเสมอ</footer>
<div id="welcome" aria-label="ยินดีต้อนรับ">
  <div class="wgrad"></div><div class="wglow"></div><div id="wparts"></div>
  <div class="wc">
    <div class="wlogo">PEX</div>
    <h1>WELCOME TO RAYFIELD UI ACADEMY</h1>
    <p class="wsub">ยินดีต้อนรับเข้าสู่เว็บไซต์เรียนรู้การสร้าง Rayfield UI</p>
    <p class="wtag">Learn. Create. Customize.</p>
    <div class="wby">Created by <span class="pex-credit"><b>PEX</b></span></div>
    <button class="wbtn" id="wEnter">ENTER WEBSITE</button>
  </div>
  <button class="wskip" id="wSkip">Skip Animation ⏭</button>
</div>
<div class="overlay" id="searchOverlay">
  <div class="modal" role="dialog" aria-label="ค้นหา">
    <input id="searchInput" placeholder="ค้นหาบทเรียน, API, โค้ด, คำอธิบาย..." autocomplete="off">
    <div id="searchResults" style="max-height:60vh;overflow:auto;padding-bottom:8px"></div>
  </div>
</div>
<div class="toast" id="toast"></div>

<script>
/* ---------- Data ---------- */
const LESSONS = [
 {n:1,lv:"Beginner",t:"Introduction to Rayfield UI",d:"รู้จัก Rayfield UI คืออะไร ใช้ทำอะไร และโครงสร้างของ Script",
  goals:["อธิบายได้ว่า Rayfield คือ UI Library สำหรับ Roblox","รู้โครงสร้างพื้นฐาน: โหลด → สร้าง Window → สร้าง Tab → สร้าง Element"],
  steps:["เปิด Roblox executor ที่รองรับ loadstring และ HttpGet","คัดลอก Script โหลด Library จากบทที่ 2","รัน Script แล้วสังเกต Window ที่ปรากฏ"],
  code:`-- ภาพรวมโครงสร้างของสคริปต์ Rayfield
-- 1) โหลด Library
local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

-- 2) สร้าง Window
local Window = Rayfield:CreateWindow({ Name = "My First Hub" })

-- 3) สร้าง Tab และ Element ภายใน Tab`,
  explain:[["loadstring(...)()","รันโค้ดที่ดึงมาจาก URL แล้วได้ตารางของ Library กลับมา"],["CreateWindow","สร้างหน้าต่างหลักของ UI"],["Tab / Element","ส่วนประกอบที่ผู้ใช้โต้ตอบได้"]],
  expect:"เห็นหน้าต่าง UI ที่มีชื่อ My First Hub ปรากฏบนหน้าจอ",
  errors:[["ไม่มี Window ขึ้น","executor ไม่รองรับ HttpGet หรือ loadstring"],["Error: HTTP 403 / ไม่สามารถเชื่อมต่อ","เครือข่ายหรือ URL ผิด ตรวจสอบ URL อีกครั้ง"]],
  warn:"ต้องใช้ Script ในสภาพแวดล้อมที่ได้รับอนุญาต เช่น Studio หรือ Executor ของตัวเองเท่านั้น"},
 {n:2,lv:"Beginner",t:"การโหลด Rayfield Library",d:"วิธีโหลด Library ด้วย loadstring และ HttpGet พร้อมตรวจสอบว่าโหลดสำเร็จ",
  goals:["โหลด Library ได้อย่างถูกต้อง","ตรวจสอบว่า Library ไม่เป็น nil ก่อนใช้งาน"],
  steps:["เขียนบรรทัดโหลด Library","เพิ่มการตรวจสอบด้วย if not Rayfield then","ทดสอบรันและดู warn ใน Output"],
  code:`local success, Rayfield = pcall(function()
    return loadstring(game:HttpGet("https://sirius.menu/rayfield"))()
end)

if not success or not Rayfield then
    warn("โหลด Rayfield ไม่สำเร็จ:", Rayfield)
    return
end

print("Rayfield โหลดสำเร็จ")`,
  explain:[["pcall(function() ... end)","รันแบบปลอดภัย ดักจับ Error ไม่ให้สคริปต์พัง"],["if not Rayfield","ป้องกันการเรียกใช้ค่า nil"],["warn / print","แสดงข้อความใน Output เพื่อ Debug"]],
  expect:"พิมพ์ 'Rayfield โหลดสำเร็จ' ใน Output เมื่อโหลดได้",
  errors:[["attempt to index nil","ลืมตรวจสอบค่า Library ก่อนเรียกใช้"]],
  warn:"ตรวจสอบเสมอว่าแหล่ง Script มาจากเอกสารทางการ และอ่านโค้ดก่อนรัน"},
 {n:3,lv:"Beginner",t:"การสร้าง Window",d:"กำหนดชื่อ หัวข้อโหลด และการบันทึกการตั้งค่าของ Window",
  goals:["สร้าง Window ด้วย CreateWindow","กำหนด LoadingTitle และ ConfigurationSaving"],
  steps:["เรียก CreateWindow พร้อมตาราง Options","กำหนด ConfigurationSaving ให้ปิดก่อนในช่วงเริ่มต้น"],
  code:`local Window = Rayfield:CreateWindow({
    Name = "My Hub",
    LoadingTitle = "My Hub",
    LoadingSubtitle = "by Me",
    ConfigurationSaving = {
        Enabled = false,
    },
    KeySystem = false,
})`,
  explain:[["Name","ชื่อที่แสดงบนหัว Window"],["LoadingTitle / LoadingSubtitle","ข้อความหน้าโหลด"],["ConfigurationSaving","เปิด/ปิดการบันทึกค่า (ดูบทที่ 21)"],["KeySystem","ปิดระบบคีย์ในบทนี้"]],
  expect:"Window แสดงชื่อ My Hub และมีหน้าจอโหลดสั้น ๆ ก่อนเปิด",
  errors:[["ไม่มีหน้าโหลด","ไม่ได้ใส่ LoadingTitle"]],
  warn:"ตัวเลือกบางตัว (เช่น KeySystem, Discord) ต้องตรวจสอบกับเอกสาร Rayfield ฉบับปัจจุบันก่อนใช้งาน"},
 {n:4,lv:"Beginner",t:"การสร้าง Tab",d:"เพิ่ม Tab ให้ Window พร้อมไอคอน",
  goals:["สร้าง Tab ด้วย Window:CreateTab","เข้าใจว่า Element ถูกเพิ่มเข้าไปใน Tab"],
  steps:["เรียก CreateTab ด้วยชื่อและไอคอน","เก็บตัวแปร Tab ไว้เพิ่ม Element ต่อ"],
  code:`local MainTab = Window:CreateTab("Main", 4483362458)
local SettingsTab = Window:CreateTab("Settings", 4483362458)`,
  explain:[["CreateTab(name, icon)","ชื่อ Tab และ Asset ID ของไอคอน (ใส่หรือไม่ใส่ก็ได้ตามเอกสาร)"],["ตัวแปร MainTab","ใช้อ้างอิงเพื่อเพิ่ม Element"]],
  expect:"เห็น Tab Main และ Settings ใน Sidebar ของ Window",
  errors:[["ไอคอนไม่ขึ้น","Asset ID ไม่ถูกต้องหรือไม่ได้รับอนุญาต"]],
  warn:"ยืนยัน Asset ID ของไอคอนก่อนใช้ในโปรเจกต์จริง"},
 {n:5,lv:"Beginner",t:"การสร้าง Section",d:"จัดกลุ่ม Element ภายใน Tab ด้วย Section",
  goals:["สร้าง Section ภายใน Tab","จัดหมวดหมู่ Element ให้อ่านง่าย"],
  steps:["เรียก CreateSection ด้วยชื่อ","วาง Element ไว้ใต้ Section"],
  code:`local MainTab = Window:CreateTab("Main", 4483362458)
MainTab:CreateSection("Player")
-- Element ที่สร้างหลังจากนี้จะอยู่ใต้ Section "Player"`,
  explain:[["CreateSection(name)","สร้างหัวข้อแบ่งกลุ่มใน Tab"]],
  expect:"เห็นหัวข้อ Player ภายในหน้า Main",
  errors:[["Section ไม่อยู่ในตำแหน่งที่คาด","สร้าง Section ก่อนหรือหลัง Element ไม่ตรงกับที่ต้องการ"]],
  warn:""},
 {n:6,lv:"Beginner",t:"การสร้าง Button",d:"สร้างปุ่มและเขียน Callback เมื่อกด",
  goals:["สร้าง Button ด้วย CreateButton","เขียน Callback ให้ทำงานเมื่อผู้ใช้กด"],
  steps:["เรียก CreateButton พร้อม Name และ Callback","ทดสอบกดปุ่มแล้วดูผลใน Output"],
  code:`local MainTab = Window:CreateTab("Main", 4483362458)

MainTab:CreateButton({
    Name = "Say Hello",
    Callback = function()
        print("Hello from Rayfield!")
        Rayfield:Notify({
            Title = "Hello",
            Content = "กดปุ่มสำเร็จ",
            Duration = 3,
        })
    end,
})`,
  explain:[["Name","ข้อความบนปุ่ม"],["Callback","ฟังก์ชันที่ทำงานทุกครั้งที่กด"],["Notify","แสดงการแจ้งเตือนสั้น ๆ"]],
  expect:"กดปุ่มแล้วมีข้อความใน Output และการแจ้งเตือนขึ้นมา",
  errors:[["กดแล้วไม่มีอะไรเกิดขึ้น","ลืมใส่ Callback หรือ Callback มี Error (ดู Output)"]],
  warn:""}
];
// บทที่ 7–28: โครงสร้างพร้อมแล้ว รอเติมเนื้อหาเต็ม
const TITLES=[null,null,null,null,null,null,"การสร้าง Toggle","การสร้าง Slider","การสร้าง Dropdown","การสร้าง Input","การสร้าง Paragraph","การสร้าง Label","Notification","Key System","Keybind","Color Picker","การจัดการ Callback","การเปลี่ยน Theme","การสร้างหลาย Tabs","การจัดระเบียบ Script","Configuration System","การบันทึกค่าการตั้งค่า","การจัดการหลายฟังก์ชัน","การสร้าง UI ขนาดใหญ่","การจัดการ Error","Debugging","การปรับแต่ง UI","Final Project"];
const LV=n=>n<=12?"Beginner":n<=20?"Intermediate":"Advanced";
for(let i=7;i<=28;i++){LESSONS.push({n:i,lv:LV(i),t:TITLES[i-1],d:"เนื้อหาบทนี้กำลังอยู่ระหว่างการเขียนรายละเอียดเต็ม",goals:[],steps:[],code:"",explain:[],expect:"",errors:[],warn:"",stub:true})}
LESSONS.sort((a,b)=>a.n-b.n);

const DOCS=[
 {cat:"Library",items:[{name:"loadstring(game:HttpGet(URL))()",desc:"โหลด Rayfield Library จาก URL",syntax:`local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()`,ex:`local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()`}]},
 {cat:"Window",items:[{name:"Rayfield:CreateWindow(options)",desc:"สร้างหน้าต่างหลัก",syntax:"Rayfield:CreateWindow({ Name, LoadingTitle, LoadingSubtitle, ConfigurationSaving, KeySystem })",ex:`local Window = Rayfield:CreateWindow({ Name = "My Hub" })`}]},
 {cat:"Tab",items:[{name:"Window:CreateTab(name, icon)",desc:"สร้าง Tab ใน Window",syntax:"Window:CreateTab(name: string, icon: number?)",ex:`local Tab = Window:CreateTab("Main", 4483362458)`}]},
 {cat:"Section",items:[{name:"Tab:CreateSection(name)",desc:"สร้างหัวข้อแบ่งกลุ่ม",syntax:"Tab:CreateSection(name: string)",ex:`Tab:CreateSection("Player")`}]},
 {cat:"Button",items:[{name:"Tab:CreateButton(options)",desc:"สร้างปุ่มกด",syntax:"Tab:CreateButton({ Name, Callback })",ex:`Tab:CreateButton({ Name = "Click", Callback = function() end })`}]},
 {cat:"Notification",items:[{name:"Rayfield:Notify(options)",desc:"แสดงการแจ้งเตือน",syntax:"Rayfield:Notify({ Title, Content, Duration })",ex:`Rayfield:Notify({ Title = "Hi", Content = "Done", Duration = 3 })`}]}
];
const CAT_ITEMS=DOCS.flatMap(c=>c.items.map(i=>({...i,cat:c.cat})));
const PLAY_TEMPLATES={
 "Basic Window":`local Window = Rayfield:CreateWindow({ Name = "Demo" })\nlocal Main = Window:CreateTab("Main")\nMain:CreateButton({ Name = "Press Me", Callback = function() end })`,
 "Toggle + Slider":`local Tab = Window:CreateTab("Main")\nTab:CreateToggle({ Name = "Auto Farm", CurrentValue = false, Callback = function(v) end })\nTab:CreateSlider({ Name = "Speed", Range = {16, 200}, Increment = 1, CurrentValue = 16, Callback = function(v) end })`,
 "Dropdown + Input":`local Tab = Window:CreateTab("Main")\nTab:CreateDropdown({ Name = "Mode", Options = {"Easy","Hard"}, CurrentOption = {"Easy"}, Callback = function(o) end })\nTab:CreateInput({ Name = "Username", PlaceholderText = "กรอกชื่อ", Callback = function(t) end })`
};

/* ---------- Storage helpers ---------- */
const store={get(k,d){try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}},set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}};
let progress=store.get("rf.done",[]);
let settings=Object.assign({theme:"dark",reduceMotion:false,animations:true,fontSize:"medium",editorTheme:"dark",accent:"purple"},store.get("rf.settings",{}));
let recent=store.get("rf.recent",[]);
const isDone=n=>progress.includes(n);
function toggleDone(n){progress=isDone(n)?progress.filter(x=>x!==n):[...progress,n];store.set("rf.done",progress);}

/* ---------- Utils ---------- */
const esc=s=>String(s).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");
function highlight(code){
  const re=/(--[^\n]*)|("(?:[^"\\\n]|\\.)*"|'(?:[^'\\\n]|\\.)*')|\b(\d+(?:\.\d+)?)\b|\b(local|function|end|if|then|else|elseif|for|while|do|return|in|nil|true|false|and|or|not|repeat|until|break)\b|\b([A-Za-z_]\w*)(?=\s*\()/g;
  let out="",last=0,m;
  while((m=re.exec(code))){
    out+=esc(code.slice(last,m.index));
    if(m[1])out+=`<span class="tk-cm">${esc(m[1])}</span>`;
    else if(m[2])out+=`<span class="tk-str">${esc(m[2])}</span>`;
    else if(m[3])out+=`<span class="tk-num">${m[3]}</span>`;
    else if(m[4])out+=`<span class="tk-kw">${m[4]}</span>`;
    else if(m[5])out+=`<span class="tk-fn">${m[5]}</span>`;
    last=re.lastIndex;
  }
  return out+esc(code.slice(last));
}
function codeBlock(code,id){
  const lines=code.split("\n").length;
  const nums=Array.from({length:lines},(_,i)=>i+1).join("\n");
  return `<div class="editor" id="${id}">
    <div class="editor-bar"><span class="dot" style="background:#F87171"></span><span class="dot" style="background:#FBBF24"></span><span class="dot" style="background:#34D399"></span>
      <span style="font-size:12px;color:#8B90A3;margin-left:6px">script.lua</span><span class="spacer"></span>
      <button class="ed-btn" data-act="copy" data-target="${id}">📋 Copy</button>
      <button class="ed-btn" data-act="selall" data-target="${id}">Select All</button>
      <button class="ed-btn" data-act="expand" data-target="${id}">⤢ Expand</button>
    </div>
    <div class="code-wrap"><div class="gutter">${nums}</div><pre class="code"><code>${highlight(code)}</code></pre></div>
  </div>`;
}
function toast(msg){const t=document.getElementById("toast");t.textContent=msg;t.classList.add("show");clearTimeout(toast._t);toast._t=setTimeout(()=>t.classList.remove("show"),1800)}
function copyText(text,btn){
  const done=()=>{if(btn){btn.classList.add("copied");btn.textContent="✅ Copied";setTimeout(()=>{btn.classList.remove("copied");btn.textContent="📋 Copy"},1400)}toast("คัดลอกโค้ดแล้ว")};
  if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(text).then(done,()=>fallbackCopy(text,done))}else fallbackCopy(text,done);
}
function fallbackCopy(text,done){const ta=document.createElement("textarea");ta.value=text;ta.style.position="fixed";ta.style.opacity="0";document.body.appendChild(ta);ta.select();try{document.execCommand("copy")}catch(e){}ta.remove();done()}

/* ---------- Router & Views ---------- */
const app=document.getElementById("app");
function route(){return location.hash.replace(/^#\/?/,"").split("/").filter(Boolean)}
function setActive(){const r=route();const key=r[0]||"home";document.querySelectorAll(".navlink").forEach(a=>a.classList.toggle("active",a.dataset.key===key||(key==="lesson"&&a.dataset.key==="beginner")))}
function render(){
  const r=route();
  app.style.animation="none";void app.offsetWidth;app.style.animation="";
  app.innerHTML=`<div class="stack">${[1,2,3].map(()=>'<div class="skel"></div>').join("")}</div>`;
  requestAnimationFrame(()=>{
    setTimeout(()=>{
      const k=r[0]||"home";
      if(k==="home")app.innerHTML=viewHome();
      else if(k==="lessons")app.innerHTML=viewLessons();
      else if(k==="lesson")app.innerHTML=viewLesson(parseInt(r[1]));
      else if(k==="docs")app.innerHTML=viewDocs();
      else if(k==="playground")app.innerHTML=viewPlayground();
      else if(k==="examples")app.innerHTML=viewExamples();
      else if(k==="progress")app.innerHTML=viewProgress();
      else if(k==="settings")app.innerHTML=viewSettings();
      else if(k==="about")app.innerHTML=viewAbout();
      else app.innerHTML=`<h2>ไม่พบหน้านี้</h2><a class="btn btn-primary" href="#/">กลับหน้าแรก</a>`;
      setActive();window.scrollTo({top:0,behavior:"instant"});
    },120);
  });
  closeSide();
}
function pct(){const total=LESSONS.length;return Math.round(progress.length/total*100)}
function progressBlock(){const p=pct();return `<div class="card"><div class="row" style="justify-content:space-between"><b>ความคืบหน้า</b><span>${progress.length}/${LESSONS.length} บท · ${p}%</span></div><div class="progress" style="margin-top:12px"><div data-w="${p}"></div></div></div>`}
function animateBars(){requestAnimationFrame(()=>document.querySelectorAll("[data-w]").forEach(el=>el.style.width=el.dataset.w+"%"))}

function viewHome(){
  const next=LESSONS.find(l=>!isDone(l.n))||LESSONS[0];
  setTimeout(animateBars,50);
  return `<section class="hero">
    <span class="badge ok">Rayfield UI · Roblox Lua</span> <span class="badge">Learn. Create. Customize.</span>
    <h1 style="margin-top:14px">MASTER RAYFIELD UI</h1>
    <p class="sub" style="max-width:560px;font-size:17px">Learn how to build beautiful and powerful Roblox interfaces with Rayfield UI.</p>
    <div class="row"><a class="btn btn-primary" href="#/lesson/${next.n}">Start Learning →</a><a class="btn btn-ghost" href="#/examples">Explore Examples</a></div>
  </section>
  <div style="margin-bottom:20px">${progressBlock()}</div>
  <div class="grid">
    ${[["🌱","Beginner Friendly","เริ่มจากศูนย์ ทีละขั้นตอน"],["🧩","Lua Code Examples","โค้ดตัวอย่างพร้อมคำอธิบาย"],["🎮","Interactive Playground","ทดลองแก้โค้ดแบบปลอดภัย"],["📚","Complete Tutorials","บทเรียนครบ 28 บท"],["⚡","Advanced UI Techniques","Config, Error handling, Debug"],["✨","Smooth Learning Experience","ติดตามความคืบหน้าอัตโนมัติ"]].map(([i,t,d])=>`<div class="card hover"><div style="font-size:28px">${i}</div><h3>${t}</h3><p>${d}</p></div>`).join("")}
  </div>
  `;
}
function lessonRow(l){
  const d=isDone(l.n);
  return `<a class="lesson-row" href="#/lesson/${l.n}"><div class="num ${d?"ok":""}">${d?"✓":l.n}</div><div style="flex:1;min-width:0"><b>${esc(l.t)}</b><p style="font-size:13px;margin-top:2px">${esc(l.d)}</p></div><span class="badge">${l.lv}</span></a>`;
}
function viewLessons(){
  const groups=["Beginner","Intermediate","Advanced"];
  return `<h1>บทเรียนทั้งหมด</h1><p class="sub">${LESSONS.length} บท · แบ่งตามระดับ</p>`+
   groups.map(g=>`<div class="section"><h2>${g}</h2><div class="stack">${LESSONS.filter(l=>l.lv===g).map(lessonRow).join("")}</div></div>`).join("");
}
function viewLesson(n){
  const l=LESSONS.find(x=>x.n===n);
  if(!l)return `<h2>ไม่พบบทเรียน</h2><a class="btn btn-ghost" href="#/lessons">กลับ</a>`;
  const idx=LESSONS.indexOf(l);const prev=LESSONS[idx-1],next=LESSONS[idx+1];
  if(l.stub)return `<div class="row" style="margin-bottom:10px"><span class="badge">${l.lv}</span><span class="badge">บทที่ ${l.n}</span></div>
   <h1>${esc(l.t)}</h1><p class="sub">${esc(l.d)}</p>
   <div class="card"><p>บทนี้ยังไม่มีเนื้อหาเต็ม ระบบบทเรียน ปุ่ม Copy และ Progress พร้อมใช้งานแล้ว เมื่อเติมเนื้อหาในโครงสร้างเดียวกันก็จะแสดงผลทันที</p></div>
   <div class="pager" style="margin-top:20px">${prev?`<a class="btn btn-ghost" href="#/lesson/${prev.n}">← บทที่ ${prev.n}</a>`:"<span></span>"}${next?`<a class="btn btn-primary" href="#/lesson/${next.n}">บทที่ ${next.n} →</a>`:""}</div>`;
  setTimeout(animateBars,50);
  const id="code-"+n;
  return `<div class="row" style="margin-bottom:10px"><span class="badge">${l.lv}</span><span class="badge">บทที่ ${l.n} / ${LESSONS.length}</span></div>
  <h1>${esc(l.t)}</h1><p class="sub">${esc(l.d)}</p>
  <div class="progress" style="margin-bottom:24px"><div data-w="${Math.round(idx/LESSONS.length*100)}"></div></div>
  <div class="lesson-grid">
    <div class="card"><h3 style="margin-top:0">🎯 จุดประสงค์การเรียนรู้</h3><ul class="steps">${l.goals.map(g=>`<li>${esc(g)}</li>`).join("")}</ul></div>
    <div class="card"><h3 style="margin-top:0">🪜 ขั้นตอนการทำ</h3><ol class="steps">${l.steps.map(s=>`<li>${esc(s)}</li>`).join("")}</ol></div>
    <div class="card"><h3 style="margin-top:0">💻 ตัวอย่างโค้ด Lua</h3>${codeBlock(l.code,id)}</div>
    <div class="card"><h3 style="margin-top:0">🔍 คำอธิบายโค้ดทีละส่วน</h3><div class="explain">${l.explain.map(([a,b])=>`<div><code>${esc(a)}</code><br><span>${esc(b)}</span></div>`).join("")}</div></div>
    <div class="card"><h3 style="margin-top:0">✅ ผลลัพธ์ที่คาดหวัง</h3><p>${esc(l.expect)}</p></div>
    <div class="card"><h3 style="margin-top:0">⚠️ ข้อผิดพลาดที่พบบ่อยและวิธีแก้ไข</h3><div class="explain">${l.errors.map(([a,b])=>`<div><b style="color:var(--text)">${esc(a)}</b><br><span>→ ${esc(b)}</span></div>`).join("")}</div>${l.warn?`<div class="warn" style="margin-top:12px">${esc(l.warn)}</div>`:""}</div>
  </div>
  <div class="row" style="margin-top:24px;justify-content:space-between">
    <button class="btn ${isDone(n)?"done":"btn-primary"}" data-act="done" data-n="${n}">${isDone(n)?"✓ เรียนจบแล้ว":"Mark as Completed"}</button>
  </div>
  <div class="pager" style="margin-top:20px">${prev?`<a class="btn btn-ghost" href="#/lesson/${prev.n}">← Previous Lesson</a>`:"<span></span>"}${next?`<a class="btn btn-primary" href="#/lesson/${next.n}">Next Lesson →</a>`:""}</div>`;
}
function viewDocs(){
  return `<h1>Documentation</h1><p class="sub">API อ้างอิงของ Rayfield UI · ตรวจสอบกับเอกสารทางการก่อนใช้งานจริง</p>
  <div class="card" style="margin-bottom:20px"><p>หมายเหตุ: รายการด้านล่างเป็นส่วนเริ่มต้น ยังไม่ครบทุกหมวด (Toggle, Slider, Dropdown, Input, Paragraph, Keybind, Configuration) และควรเทียบรายละเอียดกับเอกสาร Rayfield เวอร์ชันที่ใช้จริงก่อนนำไปใช้</p></div>
  ${DOCS.map(c=>`<div class="section"><h2>${c.cat}</h2><div class="stack">${c.items.map(i=>`<div class="card"><h3 style="margin-top:0">${esc(i.name)}</h3><p>${esc(i.desc)}</p><h3>Syntax</h3><div class="editor"><pre class="code" style="padding:12px 14px"><code>${esc(i.syntax)}</code></pre></div><h3>Example</h3>${codeBlock(i.ex,"doc-"+Math.random().toString(36).slice(2,7))}</div>`).join("")}</div></div>`).join("")}`;
}
function viewPlayground(){
  const first=Object.keys(PLAY_TEMPLATES)[0];
  setTimeout(()=>{bindPlayground();previewPlay()},50);
  return `<h1>Playground</h1><p class="sub">ทดลองแก้โค้ดตัวอย่าง ระบบจำลอง Preview ไม่ได้รันโค้ดจริง</p>
  <div class="row" style="margin-bottom:14px"><select class="sel-ctl" id="tplSel">${Object.keys(PLAY_TEMPLATES).map(k=>`<option>${k}</option>`).join("")}</select>
    <button class="btn btn-ghost" id="pCopy">📋 Copy</button><button class="btn btn-ghost" id="pClear">ล้าง</button><button class="btn btn-ghost" id="pReset">คืนค่าเริ่มต้น</button></div>
  <div class="lesson-grid" style="grid-template-columns:repeat(auto-fit,minmax(300px,1fr))">
    <div class="editor"><div class="editor-bar"><span style="font-size:12px;color:#8B90A3">Editor</span></div><textarea class="ed" id="pEd">${esc(PLAY_TEMPLATES[first])}</textarea></div>
    <div class="card"><h3 style="margin-top:0">Preview (จำลอง)</h3><div id="pPrev" class="stack"></div></div>
  </div>
  <div class="card" style="margin-top:16px"><h3 style="margin-top:0">Console จำลอง</h3><pre id="pCon" style="font:13px/1.6 Consolas,monospace;color:var(--muted);min-height:60px;white-space:pre-wrap"></pre></div>`;
}
function bindPlayground(){
  const ed=document.getElementById("pEd");
  document.getElementById("tplSel").onchange=e=>{ed.value=PLAY_TEMPLATES[e.target.value];previewPlay()};
  ed.oninput=debounce(previewPlay,250);
  document.getElementById("pCopy").onclick=e=>copyText(ed.value,e.currentTarget);
  document.getElementById("pClear").onclick=()=>{ed.value="";previewPlay()};
  document.getElementById("pReset").onclick=()=>{ed.value=PLAY_TEMPLATES[document.getElementById("tplSel").value];previewPlay()};
}
function previewPlay(){
  const ed=document.getElementById("pEd");if(!ed)return;
  const src=ed.value;const out=document.getElementById("pPrev");
  const els=[];
  const re=/Create(Button|Toggle|Slider|Dropdown|Input)\(\s*\{[^}]*?Name\s*=\s*"([^"]*)"/g;let m;
  while((m=re.exec(src)))els.push({type:m[1],name:m[2]});
  out.innerHTML=els.length?els.map(e=>`<div class="lesson-row" style="cursor:default"><div style="flex:1"><b>${esc(e.name)}</b></div><span class="badge">${e.type}</span></div>`).join(""):`<p>ไม่พบ Element — ลองเพิ่ม CreateButton / CreateToggle ฯลฯ</p>`;
  const con=document.getElementById("pCon");
  con.textContent=`[sim] พบ ${els.length} element · บรรทัด ${src.split("\n").length}`;
}
function viewExamples(){
  return `<h1>Code Examples</h1><p class="sub">ตัวอย่างโค้ดสมบูรณ์ — เพิ่มเมื่อบทเรียนเสร็จ</p>
  <div class="stack">${LESSONS.filter(l=>!l.stub).map(l=>`<a class="lesson-row" href="#/lesson/${l.n}"><div class="num">${l.n}</div><div style="flex:1"><b>${esc(l.t)}</b></div><span class="badge">ดูบทเรียน</span></a>`).join("")}</div>`;
}
function viewProgress(){
  setTimeout(animateBars,50);
  const last=LESSONS.filter(l=>isDone(l.n)).pop();
  return `<h1>Progress</h1><p class="sub">ติดตามความคืบหน้าของคุณ</p>
  <div class="grid" style="margin-bottom:20px">
   <div class="card"><p>บทเรียนทั้งหมด</p><h2>${LESSONS.length}</h2></div>
   <div class="card"><p>เรียนจบแล้ว</p><h2>${progress.length}</h2></div>
   <div class="card"><p>เปอร์เซ็นต์</p><h2>${pct()}%</h2></div>
   <div class="card"><p>บทล่าสุด</p><h2 style="font-size:17px">${last?esc(last.t):"ยังไม่มี"}</h2></div>
  </div>${progressBlock()}
  <div class="row" style="margin-top:16px"><button class="btn btn-ghost" id="resetProg">รีเซ็ตความคืบหน้า</button></div>`;
}
function viewAbout(){
  return `<h1>About</h1><p class="sub">เกี่ยวกับ PEX — RAYFIELD UI ACADEMY</p>
  <div class="card hover" style="max-width:720px"><h2>PEX — RAYFIELD UI ACADEMY</h2><p style="font-size:17px;color:var(--text);margin:6px 0 14px">Learn. Create. Customize.</p><p>แพลตฟอร์มเรียนรู้การสร้าง GUI ด้วย Rayfield UI สำหรับ Roblox ออกแบบมาเพื่อให้ผู้เรียนเข้าใจตั้งแต่พื้นฐานจนถึงการจัดการโปรเจกต์ขนาดใหญ่</p><p style="margin-top:14px">เนื้อหาอ้างอิง API ของ Rayfield ควรตรวจสอบกับเอกสารทางการก่อนนำไปใช้งานจริง</p><p class="pex-credit" style="margin-top:22px">Created by <b>PEX</b></p></div>`;
}
function viewSettings(){
  setTimeout(bindSettings,30);
  const sw=(k,label,val)=>`<div class="setting"><span>${label}</span><label class="switch"><input type="checkbox" data-set="${k}" ${val?"checked":""}><span></span></label></div>`;
  return `<h1>Settings</h1><p class="sub">ปรับแต่งประสบการณ์การใช้งาน บันทึกอัตโนมัติ</p>
  <div class="card">
   <div class="setting"><span>ธีม</span><select class="sel-ctl" data-set="theme"><option value="dark" ${settings.theme==="dark"?"selected":""}>Dark</option><option value="light" ${settings.theme==="light"?"selected":""}>Light</option></select></div>
   <div class="setting"><span>สีหลัก</span><select class="sel-ctl" data-set="accent"><option value="purple" ${settings.accent==="purple"?"selected":""}>Purple</option><option value="blue" ${settings.accent==="blue"?"selected":""}>Blue</option><option value="cyan" ${settings.accent==="cyan"?"selected":""}>Cyan</option></select></div>
   ${sw("animations","เปิดแอนิเมชัน",settings.animations)}
   ${sw("reduceMotion","ลดการเคลื่อนไหว (Reduce Motion)",settings.reduceMotion)}
   <div class="setting"><span>ขนาดตัวอักษร</span><select class="sel-ctl" data-set="fontSize"><option value="small" ${settings.fontSize==="small"?"selected":""}>เล็ก</option><option value="medium" ${settings.fontSize==="medium"?"selected":""}>กลาง</option><option value="large" ${settings.fontSize==="large"?"selected":""}>ใหญ่</option></select></div>
   <div class="setting"><span>ธีม Editor</span><select class="sel-ctl" data-set="editorTheme"><option value="dark" selected>Dark</option></select></div>
   <div class="row" style="margin-top:16px"><button class="btn btn-ghost" id="resetSet">Reset Settings</button></div>
  </div>`;
}
function bindSettings(){
  document.querySelectorAll("[data-set]").forEach(el=>el.onchange=()=>{
    const k=el.dataset.set;settings[k]=el.type==="checkbox"?el.checked:el.value;
    store.set("rf.settings",settings);applySettings();toast("บันทึกการตั้งค่าแล้ว");
  });
  document.getElementById("resetSet").onclick=()=>{settings={theme:"dark",reduceMotion:false,animations:true,fontSize:"medium",editorTheme:"dark",accent:"purple"};store.set("rf.settings",settings);applySettings();render();toast("รีเซ็ตแล้ว")};
}
function applySettings(){
  document.documentElement.dataset.theme=settings.theme==="light"?"light":"dark";
  document.body.classList.toggle("reduce-motion",!!settings.reduceMotion);
  document.body.classList.toggle("no-anim",!settings.animations);
  document.body.classList.remove("fs-small","fs-large");
  if(settings.fontSize==="small")document.body.classList.add("fs-small");
  if(settings.fontSize==="large")document.body.classList.add("fs-large");
}

/* ---------- Sidebar ---------- */
const NAV=[
 {key:"home",href:"#/",label:"Dashboard",icon:"M3 12l9-9 9 9M5 10v10h14V10"},
 {key:"getting",href:"#/lesson/1",label:"Getting Started",icon:"M12 2l3 7h7l-5.5 4 2 7L12 16l-6.5 4 2-7L2 9h7z"},
 {grp:"Learning Path"},
 {key:"beginner",href:"#/lesson/1",label:"Beginner",icon:"M4 4h16v4H4zM4 12h16v4H4z"},
 {key:"intermediate",href:"#/lesson/13",label:"Intermediate",icon:"M3 17l6-6 4 4 8-8"},
 {key:"advanced",href:"#/lesson/21",label:"Advanced",icon:"M12 2v20M2 12h20"},
 {grp:"Resources"},
 {key:"docs",href:"#/docs",label:"Documentation",icon:"M4 4h12l4 4v12H4z"},
 {key:"playground",href:"#/playground",label:"Playground",icon:"M5 3l14 9-14 9z"},
 {key:"examples",href:"#/examples",label:"Code Examples",icon:"M8 6l-6 6 6 6M16 6l6 6-6 6"},
 {key:"progress",href:"#/progress",label:"Progress",icon:"M4 20V10M10 20V4M16 20v-8M22 20H2"},
 {key:"about",href:"#/about",label:"About",icon:"M12 2a10 10 0 100 20 10 10 0 000-20zM12 8h.01M11 12h1v5h1"},
 {key:"settings",href:"#/settings",label:"Settings",icon:"M12 8a4 4 0 100 8 4 4 0 000-8z"}
];
document.getElementById("sideNav").innerHTML=NAV.map(n=>n.grp?`<div class="grp">${n.grp}</div>`:`<a class="navlink" data-key="${n.key}" href="${n.href}"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="${n.icon}"/></svg><span class="lbl">${n.label}</span></a>`).join("");
const side=document.getElementById("side"),scrim=document.getElementById("scrim");
function closeSide(){side.classList.remove("open");scrim.classList.remove("show")}
document.getElementById("burger").onclick=()=>{const o=side.classList.toggle("open");scrim.classList.toggle("show",o)};
scrim.onclick=closeSide;
document.getElementById("collapseBtn").onclick=()=>side.classList.toggle("collapsed");

/* ---------- Search ---------- */
const ov=document.getElementById("searchOverlay"),si=document.getElementById("searchInput"),sr=document.getElementById("searchResults");
let selIdx=0,curResults=[];
function openSearch(){ov.classList.add("show");si.value="";runSearch("");setTimeout(()=>si.focus(),60)}
function closeSearch(){ov.classList.remove("show")}
function hl(text,q){const s=esc(text);if(!q)return s;const re=new RegExp(q.replace(/[.*+?^${}()|[\]\\]/g,"\\$&"),"ig");return s.replace(re,m=>`<mark>${m}</mark>`)}
function runSearch(q){
  q=q.trim();
  if(!q){
    const rec=recent.slice(0,5).map(r=>({type:"recent",label:r,href:"#/lessons"}));
    const sug=LESSONS.filter(l=>!l.stub).slice(0,4).map(l=>({type:"บทเรียน",label:l.t,sub:l.d,href:"#/lesson/"+l.n}));
    curResults=[...rec,...sug];
  }else{
    const ql=q.toLowerCase();
    const lessons=LESSONS.filter(l=>[l.t,l.d,l.code].join(" ").toLowerCase().includes(ql)).map(l=>({type:"บทเรียน",label:l.t,sub:l.d,href:"#/lesson/"+l.n,q}));
    const apis=CAT_ITEMS.filter(i=>[i.name,i.desc,i.ex].join(" ").toLowerCase().includes(ql)).map(i=>({type:"API",label:i.name,sub:i.desc,href:"#/docs",q}));
    curResults=[...lessons,...apis].slice(0,12);
  }
  selIdx=0;
  sr.innerHTML=curResults.length?curResults.map((r,i)=>`<a class="res ${i===0?"sel":""}" href="${r.href}" data-i="${i}" data-q="${esc(r.label)}">${r.type} · ${hl(r.label,r.q)}${r.sub?`<small>${hl(r.sub,r.q)}</small>`:""}</a>`).join(""):`<div class="res"><small>ไม่พบผลลัพธ์</small></div>`;
}
const debouncedSearch=debounce(runSearch,180);
si.addEventListener("input",e=>debouncedSearch(e.target.value));
si.addEventListener("keydown",e=>{
  const items=[...sr.querySelectorAll(".res[href]")];
  if(e.key==="ArrowDown"||e.key==="ArrowUp"){e.preventDefault();selIdx=(selIdx+(e.key==="ArrowDown"?1:-1)+items.length)%items.length;items.forEach((el,i)=>el.classList.toggle("sel",i===selIdx));items[selIdx]?.scrollIntoView({block:"nearest"})}
  if(e.key==="Enter"&&items[selIdx]){const r=curResults[selIdx];if(r&&r.q!==undefined){recent=[r.label,...recent.filter(x=>x!==r.label)].slice(0,6);store.set("rf.recent",recent)}location.hash=items[selIdx].getAttribute("href").slice(1);closeSearch()}
  if(e.key==="Escape")closeSearch();
});
sr.addEventListener("click",e=>{const a=e.target.closest("a.res");if(a){recent=[a.dataset.q,...recent.filter(x=>x!==a.dataset.q)].slice(0,6);store.set("rf.recent",recent)}closeSearch()});
document.getElementById("openSearch").onclick=openSearch;
ov.addEventListener("click",e=>{if(e.target===ov)closeSearch()});
document.addEventListener("keydown",e=>{
  if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()==="k"){e.preventDefault();ov.classList.contains("show")?closeSearch():openSearch()}
});

/* ---------- Global events ---------- */
document.addEventListener("click",e=>{
  const b=e.target.closest("[data-act]");if(!b)return;
  const act=b.dataset.act;
  if(act==="copy"){const code=document.querySelector(`#${b.dataset.target} code`);copyText(code.textContent,b)}
  if(act==="selall"){const code=document.querySelector(`#${b.dataset.target} code`);const r=document.createRange();r.selectNodeContents(code);const s=getSelection();s.removeAllRanges();s.addRange(r);toast("เลือกทั้งหมดแล้ว")}
  if(act==="expand"){const ed=document.getElementById(b.dataset.target);ed.classList.toggle("expanded");b.textContent=ed.classList.contains("expanded")?"⤡ Collapse":"⤢ Expand"}
  if(act==="done"){const n=parseInt(b.dataset.n);toggleDone(n);render();toast(isDone(n)?"ทำเครื่องหมายว่าเรียนจบแล้ว":"ยกเลิกเครื่องหมายแล้ว")}
});
document.addEventListener("click",e=>{if(e.target.id==="resetProg"){progress=[];store.set("rf.done",progress);render();toast("รีเซ็ตแล้ว")}});
document.getElementById("themeBtn").onclick=()=>{settings.theme=settings.theme==="dark"?"light":"dark";store.set("rf.settings",settings);applySettings();toast(settings.theme==="dark"?"โหมดมืด":"โหมดสว่าง")};
window.addEventListener("hashchange",render);

function debounce(fn,ms){let t;return (...a)=>{clearTimeout(t);t=setTimeout(()=>fn(...a),ms)}}

/* ---------- Init ---------- */
function initWelcome(){
  const w=document.getElementById("welcome");if(!w)return;
  let seen=false;try{seen=sessionStorage.getItem("pex.welcome")==="1"}catch(e){}
  if(seen){w.remove();return}
  if(settings.reduceMotion||!settings.animations)w.classList.add("instant");
  const p=document.getElementById("wparts");
  for(let i=0;i<26;i++){const s=document.createElement("span");s.className="wp";const sz=2+Math.random()*4;s.style.cssText=`left:${Math.random()*100}%;bottom:-10px;width:${sz}px;height:${sz}px;animation-duration:${14+Math.random()*16}s;animation-delay:${-Math.random()*20}s`;p.appendChild(s)}
  const close=()=>{try{sessionStorage.setItem("pex.welcome","1")}catch(e){}w.classList.add("out");setTimeout(()=>w.remove(),650)};
  document.getElementById("wEnter").onclick=e=>{const b=e.currentTarget;const r=document.createElement("span");r.className="ripple";const rc=b.getBoundingClientRect();const d=Math.max(rc.width,rc.height);r.style.cssText=`width:${d}px;height:${d}px;left:${e.clientX-rc.left-d/2}px;top:${e.clientY-rc.top-d/2}px`;b.appendChild(r);setTimeout(close,260)};
  document.getElementById("wSkip").onclick=()=>w.classList.add("instant");
  const onKey=e=>{if(e.key==="Enter"&&document.getElementById("welcome")){document.removeEventListener("keydown",onKey);close()}};
  document.addEventListener("keydown",onKey);
}
applySettings();
initWelcome();
if(!location.hash)location.hash="#/";
render();
</script>
</body>
</html>
