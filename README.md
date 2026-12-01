<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Atom Quest</title>
<style>
:root{--bg:#070b1f;--card:#0f1530;--tx:#eef0ff;--mu:#9aa6d8;--pu:#a855f7;--bl:#38bdf8;--gr:#22c55e;--or:#f59e0b;--ok:#4ade80;--bad:#f87171;--bd:#26305e;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;color:var(--tx);font:16px/1.4 "Poppins",system-ui,-apple-system,"Segoe UI",sans-serif;background:radial-gradient(ellipse at 50% 18%,#1b1f5e 0,#0a0e2a 45%,#050817 100%) fixed}
#app{max-width:520px;margin:0 auto;padding:14px 14px 28px}
.hd{display:flex;align-items:center;gap:10px}
.logo{display:flex;align-items:center;gap:8px;font-weight:700;font-size:20px;flex:1}
.lv{display:flex;align-items:center;gap:8px;border:1px solid var(--bd);border-radius:16px;padding:6px 12px;background:#0c1230}
.lv small{display:block;color:var(--mu);font-size:11px;text-align:right}
.xb{width:80px;height:7px;background:#232b57;border-radius:6px;overflow:hidden}.xb i{display:block;height:100%;background:linear-gradient(90deg,#7c3aed,#c084fc)}
.gear{width:42px;height:42px;border-radius:50%;border:1px solid var(--bd);background:#0c1230;color:#9aa6ff;font-size:20px;cursor:pointer;padding:0}
.hero{position:relative;text-align:center;padding:10px 0 4px}
#bloom{position:fixed;left:0;right:0;top:0;height:50vh;z-index:0;overflow:hidden;isolation:isolate;opacity:.8;-webkit-mask-image:linear-gradient(#000 55%,transparent);mask-image:linear-gradient(#000 55%,transparent);pointer-events:none}
#bloom .pt{position:absolute;left:50%;top:50%;width:var(--bs,100px);height:var(--bs,100px);margin:calc(var(--bs,100px)*-.5) 0 0 calc(var(--bs,100px)*-.5);border-radius:50%;mix-blend-mode:lighten;background:radial-gradient(circle at 50% 0%,oklch(0.12 0.03 290),oklch(0.32 0.15 290),oklch(0.6 0.22 295))}
#bglow{position:absolute;left:50%;top:50%;width:calc(var(--bs,100px)*6);height:calc(var(--bs,100px)*6);border-radius:50%;background:radial-gradient(circle,oklch(0.6 0.22 295/.35),transparent 62%);transform:translate(-50%,-50%)}
#app{position:relative;z-index:1}
#halftone{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none;opacity:.5;filter:hue-rotate(-80deg) saturate(1.1) brightness(.8)}
.orb{height:230px;display:grid;place-items:center}
#gw{font:11px ui-monospace,Menlo,monospace;text-transform:uppercase;letter-spacing:.42em;color:rgba(226,232,255,.9);transition:opacity .7s;text-shadow:0 1px 12px #070b1f}
.bh{text-align:center;font:10px ui-monospace,Menlo,monospace;text-transform:uppercase;letter-spacing:.3em;color:var(--mu);opacity:.7;margin-top:14px}
.t1{font-size:54px;font-weight:800;font-style:italic;line-height:1;margin:-8px 0 0;letter-spacing:1px}
.t2{font-size:54px;font-weight:800;font-style:italic;line-height:1;background:linear-gradient(180deg,#c084fc,#7c3aed);-webkit-background-clip:text;background-clip:text;color:transparent}
.tag{color:var(--mu);font-size:15px;margin:10px 0 18px;display:flex;align-items:center;gap:10px;justify-content:center}
.tag:before,.tag:after{content:"";height:1px;width:40px;background:linear-gradient(90deg,transparent,#7c3aed)}.tag:after{transform:scaleX(-1)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.m{--c:var(--pu);position:relative;text-align:left;color:var(--tx);cursor:pointer;font:inherit;border:2px solid var(--c);border-radius:20px;padding:14px;min-height:170px;background:linear-gradient(160deg,color-mix(in srgb,var(--c) 28%,#0a0e2a),#0a0e2a 80%);box-shadow:0 0 18px color-mix(in srgb,var(--c) 45%,transparent),inset 0 0 18px color-mix(in srgb,var(--c) 18%,transparent)}
.m svg{width:56px;height:56px;display:block;margin-bottom:6px}
.m b{display:block;font-size:18px;line-height:1.15}.m span{display:block;color:#c7cdf0;font-size:12.5px;margin-top:6px}
.m i{position:absolute;right:12px;bottom:12px;width:32px;height:32px;border-radius:50%;border:2px solid var(--c);display:grid;place-items:center;font-style:normal;background:#0a0e2a}
.foot{text-align:center;color:var(--mu);font-style:italic;margin-top:22px}.foot em{color:#c084fc;font-weight:600}
.panel{background:rgba(15,21,48,.85);border:1px solid var(--bd);border-radius:18px;padding:18px;margin:12px 0}
.top{display:flex;justify-content:space-between;font-weight:600;margin-top:8px}
.bar{height:8px;background:#232b57;border-radius:8px;overflow:hidden;margin:10px 0}.bar i{display:block;height:100%;background:linear-gradient(90deg,#7c3aed,#38bdf8)}
.f{font-size:46px;text-align:center;font-weight:700;margin:6px 0;text-shadow:0 0 18px #38bdf877}
.q{text-align:center;font-size:18px}.mu{color:var(--mu);font-size:14px}
button.o{display:block;width:100%;margin:8px 0;padding:13px;font:inherit;font-size:17px;color:var(--tx);background:#0f1530;border:2px solid var(--bd);border-radius:14px;cursor:pointer}
button.o.ok{border-color:var(--ok);background:#14532d66}button.o.bad{border-color:var(--bad);background:#7f1d1d66}
button.g{display:block;width:100%;margin:8px 0;padding:13px;font:inherit;font-weight:600;color:#fff;border:0;border-radius:14px;cursor:pointer;background:linear-gradient(90deg,#7c3aed,#c026d3)}
button.s{display:block;width:100%;margin:8px 0;padding:11px;font:inherit;color:var(--mu);background:transparent;border:1px solid var(--bd);border-radius:14px;cursor:pointer}
.row{display:flex;align-items:center;gap:8px;margin:6px 0}.row b{flex:1}.row button{width:46px;height:40px;border-radius:10px;border:2px solid var(--bd);background:#0f1530;color:var(--tx);font-size:20px;cursor:pointer}.row span{width:26px;text-align:center;font-size:20px;font-weight:700}
.fb{min-height:46px;text-align:center;margin-top:6px;font-weight:600}
.big{font-size:60px;text-align:center}
</style></head><body><canvas id="halftone" aria-hidden="true"></canvas><div id="bloom"><div id="bglow"></div></div><div id="app"></div>
<script>
const EL={H:"Hydrogen",O:"Oxygen",N:"Nitrogen",Cl:"Chlorine",F:"Fluorine",C:"Carbon"};
const M=[["Hydrogen",{H:2}],["Oxygen",{O:2}],["Nitrogen",{N:2}],["Chlorine",{Cl:2}],["Fluorine",{F:2}],["Ozone",{O:3}],["Water",{H:2,O:1}],["Hydrogen peroxide",{H:2,O:2}],["Ammonia",{N:1,H:3}],["Methane",{C:1,H:4}],["Carbon dioxide",{C:1,O:2}],["Carbon monoxide",{C:1,O:1}],["Nitric oxide",{N:1,O:1}]];
const fm=c=>Object.entries(c).map(([s,n])=>s+(n>1?"<sub>"+n+"</sub>":"")).join("");
const tot=c=>Object.values(c).reduce((a,b)=>a+b,0);
const sh=a=>a.map(x=>[Math.random(),x]).sort((a,b)=>a[0]-b[0]).map(x=>x[1]);
const desc=c=>Object.entries(c).map(([s,k])=>k+" "+EL[s]).join(" + ");
const $=document.getElementById("app");
let XP=0,S;
try{XP=parseInt(localStorage.getItem("aq_xp"))||0}catch(e){}
const save=()=>{try{localStorage.setItem("aq_xp",XP)}catch(e){}};
const atomSvg=`<svg viewBox="0 0 100 100" fill="none" stroke-width="3"><g stroke="#38bdf8"><ellipse cx="50" cy="50" rx="42" ry="16"/><ellipse cx="50" cy="50" rx="42" ry="16" transform="rotate(60 50 50)" stroke="#a855f7"/><ellipse cx="50" cy="50" rx="42" ry="16" transform="rotate(120 50 50)" stroke="#60a5fa"/></g><circle cx="50" cy="50" r="9" fill="#e0f2fe" stroke="none"/></svg>`;
const ic={
a:`<svg viewBox="0 0 100 100" fill="none" stroke="#c084fc" stroke-width="4"><ellipse cx="50" cy="50" rx="42" ry="16"/><ellipse cx="50" cy="50" rx="42" ry="16" transform="rotate(60 50 50)"/><ellipse cx="50" cy="50" rx="42" ry="16" transform="rotate(120 50 50)"/><circle cx="50" cy="50" r="9" fill="#e9d5ff" stroke="none"/></svg>`,
n:`<svg viewBox="0 0 100 100"><g stroke="#94a3b8" stroke-width="4"><path d="M50 18L24 60M50 18L78 62M24 60L52 84M78 62L52 84"/></g><g fill="#0ea5e9"><circle cx="50" cy="18" r="13"/><circle cx="22" cy="60" r="12"/><circle cx="80" cy="62" r="12"/><circle cx="52" cy="84" r="11"/></g></svg>`,
b:`<svg viewBox="0 0 100 100"><g stroke="#ef4444" stroke-width="6"><path d="M50 30L24 68M50 30L76 68"/></g><circle cx="50" cy="28" r="17" fill="#ef4444"/><circle cx="22" cy="72" r="15" fill="#e5e7eb"/><circle cx="78" cy="72" r="15" fill="#e5e7eb"/></svg>`,
s:`<svg viewBox="0 0 100 100"><rect x="14" y="22" width="50" height="62" rx="8" fill="#5b21b6" transform="rotate(-14 40 50)"/><rect x="26" y="16" width="50" height="62" rx="8" fill="#6d28d9" transform="rotate(-4 50 50)"/><rect x="38" y="14" width="50" height="66" rx="8" fill="#7c3aed" stroke="#c4b5fd" stroke-width="2"/><circle cx="63" cy="47" r="7" fill="#ede9fe"/></svg>`};
const lvl=()=>Math.floor(XP/100)+1;
function home(){
$.innerHTML=`<div class="hd"><div class="logo"><span style="width:38px;height:38px;display:block">${atomSvg}</span>Atom Quest</div>
<div class="lv"><span style="font-size:22px">🧪</span><div><b>Lv. ${lvl()}</b><div class="xb"><i style="width:${XP%100}%"></i></div><small>${XP%100} / 100 XP</small></div></div>
<button class="gear" aria-label="Settings" onclick="settings()">⚙</button></div>
<div class="hero"><div class="orb"><span id="gw"></span></div><div class="t1">ATOM</div><div class="t2">QUEST</div></div>
<div class="tag">Learn • Play • Master Chemistry</div>
<div class="grid">
<button class="m" style="--c:#a855f7" onclick="start('count')">${ic.a}<b>Count the Atoms</b><span>Find the number of atoms in a molecule!</span><i>›</i></button>
<button class="m" style="--c:#38bdf8" onclick="start('name')">${ic.n}<b>Name That Formula</b><span>Guess the molecule from its formula!</span><i>›</i></button>
<button class="m" style="--c:#22c55e" onclick="start('build')">${ic.b}<b>Build the Molecule</b><span>Assemble the right atoms!</span><i>›</i></button>
<button class="m" style="--c:#f59e0b" onclick="start('study')">${ic.s}<b>Study Cards</b><span>Learn &amp; revise molecules!</span><i>›</i></button></div>
<div class="foot">🧪 Science is the key to a <em>brighter future!</em></div><div class="bh" id="bh">move to shape · click to pin</div>`}
function settings(){$.innerHTML=`<h2>⚙ Settings</h2><div class="panel"><p>Level ${lvl()} · ${XP} XP total</p><button class="s" onclick="if(confirm('Reset all XP?')){XP=0;save();home()}">Reset progress</button></div><button class="g" onclick="home()">← Back</button>`}
function start(m){if(m==="study")return study();S={m,i:0,sc:0,st:0,best:0,lv:3,qs:sh(M).slice(0,10),b:{}};q()}
function study(){$.innerHTML=`<h2>📖 Study Cards</h2>`+M.map(([n,c])=>`<div class="panel" style="margin:8px 0"><b>${n}</b><span style="float:right;font-size:22px;color:#7dd3fc">${fm(c)}</span><div class="mu">${desc(c)} = ${tot(c)} atoms</div></div>`).join("")+`<button class="g" onclick="home()">← Back</button>`}
function hdr(){return`<div class="top"><span>⭐ ${S.sc}</span><span>🔥 ${S.st}</span><span>${"❤️".repeat(S.lv)}</span></div><div class="bar"><i style="width:${S.i*10}%"></i></div>`}
function q(){
if(S.i>=10||S.lv<=0)return end();
const [n,c]=S.qs[S.i];let h=`<button class="s" style="width:auto;padding:6px 14px;margin:0" onclick="home()">← Menu</button>`+hdr();
if(S.m==="count"){
const k=Object.keys(c),tt=Math.random()<.4,s=k[Math.floor(Math.random()*k.length)],ans=tt?tot(c):c[s];
const o=new Set([ans]);while(o.size<4)o.add(1+Math.floor(Math.random()*6));
h+=`<div class="panel"><div class="mu" style="text-align:center">${n}</div><div class="f">${fm(c)}</div><div class="q">${tt?"How many <b>atoms in total</b>?":"How many <b>"+EL[s]+"</b> atoms?"}</div></div>`+sh([...o]).map(v=>`<button class="o" data-a="${v}" onclick="ch(this,${v}===${ans},'${ans}')">${v}</button>`).join("");
S.hint=`${desc(c)} = ${tot(c)} atoms`}
if(S.m==="name"){
const o=sh([n,...sh(M.filter(x=>x[0]!==n)).slice(0,3).map(x=>x[0])]);
h+=`<div class="panel"><div class="mu" style="text-align:center">Which substance is this?</div><div class="f">${fm(c)}</div></div>`+o.map(v=>`<button class="o" data-a="${v}" onclick="ch(this,'${v}'==='${n}','${n}')">${v}</button>`).join("");
S.hint=`${fm(c)} is ${n}`}
if(S.m==="build"){
S.b={H:0,O:0,N:0,Cl:0,F:0,C:0};
h+=`<div class="panel"><div class="q">Build <b>${n}</b></div><div class="mu" style="text-align:center;margin-bottom:6px">Set the right number of each atom</div>`+Object.keys(S.b).map(s=>`<div class="row"><b>${EL[s]} (${s})</b><button onclick="bd('${s}',-1)">−</button><span id="b${s}">0</span><button onclick="bd('${s}',1)">+</button></div>`).join("")+`</div><div id="act"><button class="g" onclick="chk()">Check ✔</button></div>`;
S.hint=`${n} = ${desc(c)}`}
$.innerHTML=h+`<div class="fb" id="fb"></div>`}
function bd(s,d){S.b[s]=Math.max(0,Math.min(6,S.b[s]+d));document.getElementById("b"+s).textContent=S.b[s]}
function chk(){const c=S.qs[S.i][1];let ok=true;for(const s in S.b)if((c[s]||0)!==S.b[s])ok=false;res(ok);document.getElementById("act").innerHTML=`<button class="g" onclick="nx()">Next →</button>`}
function ch(b,ok,ans){document.querySelectorAll("button[data-a]").forEach(x=>{x.disabled=true;if(x.dataset.a===ans)x.classList.add("ok")});if(!ok)b.classList.add("bad");res(ok);b.parentNode.insertAdjacentHTML("beforeend",`<button class="g" onclick="nx()">Next →</button>`)}
function res(ok){if(ok){S.st++;S.best=Math.max(S.best,S.st);S.sc+=10+Math.min(S.st,5)*2}else{S.st=0;S.lv--}
document.getElementById("fb").innerHTML=(ok?`<span style="color:var(--ok)">✅ Correct!</span>`:`<span style="color:var(--bad)">❌ Not quite.</span>`)+`<div class="mu">${S.hint}</div>`}
function nx(){S.i++;q()}
function end(){
const w=S.lv>0,old=lvl();XP+=S.sc;save();const up=lvl()>old;
$.innerHTML=`<div class="panel"><div class="big">${up?"🚀":w?"🏆":"💔"}</div><h2 style="text-align:center;margin:0">${w?"Round complete!":"Out of lives"}</h2><p class="q">Score <b>${S.sc}</b> · Best streak <b>${S.best}</b><br><span style="color:#c084fc">+${S.sc} XP</span>${up?`<br>🎉 Level up! Lv. ${lvl()}`:""}</p></div><button class="g" onclick="start('${S.m}')">Play again</button><button class="s" onclick="home()">Main menu</button>`}
/* Breath Bloom – vanilla port of the breath-bloom.tsx component (breathing petals, pointer shaping, click to pin) */
(()=>{
const B=document.getElementById("bloom"),G=document.getElementById("bglow"),N=6,W=["Breathe in","Hold","Breathe out","Pinned"];
const K=[{at:0,a:1.5,s:1},{at:.5,a:1,s:3},{at:1,a:1.5,s:3}];
const bez=(x1,y1,x2,y2)=>{const c=(a,b,t)=>{const u=1-t;return 3*u*u*t*a+3*u*t*t*b+t*t*t};return x=>{if(x<=0)return 0;if(x>=1)return 1;let lo=0,hi=1,t=x;for(let i=0;i<32;i++){c(x1,x2,t)<x?lo=t:hi=t;t=(lo+hi)/2}return c(y1,y2,t)}};
const ease=bez(.8,0,.2,1);
const samp=x=>{let i=0;while(i<K.length-2&&x>K[i+1].at)i++;const a=K[i],b=K[i+1],e=ease((x-a.at)/(b.at-a.at));return{a:a.a+(b.a-a.a)*e,s:a.s+(b.s-a.s)*e}};
const ps=[...Array(N)].map(()=>{const d=document.createElement("div");d.className="pt";B.appendChild(d);return d});
let size=100,last=0,clock=0,pin=null,ptr={x:.5,y:.5,on:false},raf=0,cur={a:1.5,s:1};
const red=matchMedia("(prefers-reduced-motion:reduce)").matches;
const meas=()=>{size=Math.min(140,Math.max(36,Math.min(B.clientWidth,B.clientHeight)*.13));B.style.setProperty("--bs",size+"px")};
new ResizeObserver(meas).observe(B);meas();
const tf=(i,p)=>{const d=360/N*i+30,r=d*Math.PI/180,R=p.a*size;return`translate(${(Math.cos(r)*R).toFixed(2)}px,${(-Math.sin(r)*R).toFixed(2)}px) scale(${Math.max(0,p.s).toFixed(4)}) rotate(${(17-d).toFixed(2)}deg)`};
const pose=(x,y)=>({a:5*Math.min(1,Math.max(0,x)),s:.15+7.85*Math.min(1,Math.max(0,y))});
function fr(now){
raf=0;const dt=last?Math.min(.1,(now-last)/1e3):0;last=now;
if(!red)clock+=dt;
const u=((clock/4.01)%2+2)%2,fw=u<1,x=red?.5:fw?u:2-u,st=red?-1:x>=.5?1:fw?0:2;
const gw=document.getElementById("gw"),steer=!!gw&&ptr.on;
const T=pin||(steer?pose(ptr.x,ptr.y):samp(x));
const k=1-Math.exp(-7*dt);cur.a+=(T.a-cur.a)*k;cur.s+=(T.s-cur.s)*k;
ps.forEach((p,i)=>p.style.transform=tf(i,cur));
G.style.transform=`translate(-50%,-50%) scale(${((cur.a+cur.s*.5+.5)/3).toFixed(4)})`;
G.style.opacity=.35*Math.min(1,.35+cur.s/4);
const ns=pin?3:steer?-1:st;
if(gw&&gw.dataset.k!==""+ns){gw.dataset.k=""+ns;gw.textContent=W[ns]||"";gw.style.opacity=ns<0?0:1;
const bh=document.getElementById("bh");if(bh)bh.textContent=pin?"pinned · click to let it breathe":"move to shape · click to pin"}
if(!document.hidden)raf=requestAnimationFrame(fr)}
const wake=()=>{if(!raf&&!document.hidden){last=0;raf=requestAnimationFrame(fr)}};
const loc=e=>{const r=B.getBoundingClientRect(),x=(e.clientX-r.left)/r.width,y=(e.clientY-r.top)/r.height;return{x,y,in:x>=0&&x<=1&&y>=0&&y<=1}};
addEventListener("pointermove",e=>{if(e.pointerType==="touch")return;const l=loc(e);ptr={x:l.x,y:l.y,on:l.in}});
document.documentElement.addEventListener("pointerleave",()=>{ptr.on=false});
addEventListener("pointerdown",e=>{if(!document.getElementById("gw")||e.target.closest("button"))return;const l=loc(e);if(!l.in)return;pin=pin?null:pose(l.x,l.y)});
document.addEventListener("visibilitychange",wake);wake();
})();
/* Halftone Flow – WebGL halftone shader from halftone-flow.tsx, drawn straight to a canvas (no iframe). Tinted to the purple theme with hue-rotate. */
(()=>{
const cv=document.getElementById("halftone"),gl=cv.getContext("webgl");if(!gl)return;
const SC=.6,red=matchMedia("(prefers-reduced-motion:reduce)").matches;
const vs="attribute vec4 p;void main(){gl_Position=p;}";
const fs=`#ifdef GL_FRAGMENT_PRECISION_HIGH
precision highp float;
#else
precision mediump float;
#endif
uniform vec2 R;uniform float T,G;
mat2 rot(float a){float s=sin(a),c=cos(a);return mat2(c,-s,s,c);}
void main(){
vec2 p=gl_FragCoord.xy/R*2.0-1.0;p.x*=R.x/R.y;
vec2 f=p;float t=T*0.4;
for(float i=1.0;i<4.0;i++){f*=rot(t*0.1);f.x+=sin(f.y*2.0*i+t)*0.5;f.y+=cos(f.x*1.5*i-t*0.8)*0.5;}
float k=sin(f.x*2.0+f.y*3.0)*0.5+0.5;
vec3 c=mix(vec3(0.02,0.0,0.0),vec3(0.8,0.1,0.05),smoothstep(0.2,0.6,k));
c=mix(c,vec3(1.0,0.6,0.2),smoothstep(0.7,1.0,k));
vec2 q=fract(gl_FragCoord.xy/G)-0.5;
float m=smoothstep(k*0.45,k*0.45-0.1,length(q));
gl_FragColor=vec4(mix(vec3(0.0),c,m)+c*0.15,1.0);}`;
const sh=(t,src)=>{const o=gl.createShader(t);gl.shaderSource(o,src);gl.compileShader(o);return gl.getShaderParameter(o,gl.COMPILE_STATUS)?o:null};
const v=sh(gl.VERTEX_SHADER,vs),f=sh(gl.FRAGMENT_SHADER,fs);if(!v||!f)return;
const pr=gl.createProgram();gl.attachShader(pr,v);gl.attachShader(pr,f);gl.linkProgram(pr);gl.useProgram(pr);
gl.bindBuffer(gl.ARRAY_BUFFER,gl.createBuffer());
gl.bufferData(gl.ARRAY_BUFFER,new Float32Array([-1,1,1,1,-1,-1,1,-1]),gl.STATIC_DRAW);
const pl=gl.getAttribLocation(pr,"p");gl.enableVertexAttribArray(pl);gl.vertexAttribPointer(pl,2,gl.FLOAT,false,0,0);
const uR=gl.getUniformLocation(pr,"R"),uT=gl.getUniformLocation(pr,"T"),uG=gl.getUniformLocation(pr,"G");
const rs=()=>{cv.width=Math.max(1,innerWidth*SC|0);cv.height=Math.max(1,innerHeight*SC|0);gl.viewport(0,0,cv.width,cv.height)};
addEventListener("resize",()=>{rs();draw(t0)});rs();
let t0=0,raf=0,start=performance.now();
function draw(t){t0=t;gl.uniform2f(uR,cv.width,cv.height);gl.uniform1f(uT,t);gl.uniform1f(uG,6*SC);gl.drawArrays(gl.TRIANGLE_STRIP,0,4)}
function loop(now){raf=0;draw((now-start)/1000);if(!document.hidden&&!red)raf=requestAnimationFrame(loop)}
const wake=()=>{if(!raf&&!document.hidden){raf=requestAnimationFrame(loop)}};
document.addEventListener("visibilitychange",wake);wake();
})();
home();
</script></body></html>
