
<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Air Strings</title>
<style>
html,body{margin:0;height:100%;background:#0d0e10;color:#fff;font:14px system-ui,sans-serif;overflow:hidden}
video{position:fixed;width:1px;height:1px;opacity:0;pointer-events:none}canvas{position:fixed;inset:0;width:100%;height:100%}
#start{position:fixed;inset:0;display:flex;flex-direction:column;gap:14px;align-items:center;justify-content:center;text-align:center;padding:24px;background:#0d0e10;z-index:3}
button{font:inherit;padding:10px 18px;border:0;border-radius:8px;background:#fff;color:#000;cursor:pointer}
#bar{position:fixed;left:8px;top:8px;display:flex;gap:6px;z-index:2}#bar button{padding:6px 10px;opacity:.85}
#panel{position:fixed;right:8px;bottom:8px;width:min(360px,88vw);background:#000c;border:1px solid #fff6;font:11px/1.6 ui-monospace,monospace;padding:4px 8px;z-index:1;pointer-events:none;white-space:pre;overflow:hidden}
</style></head><body>
<video playsinline muted></video><canvas></canvas>
<div id="bar"><button id="undo">Undo</button><button id="clear">Clear</button></div>
<div id="panel"></div>
<div id="start"><h2>Air Strings</h2>
<div>Pinch with both hands and pull apart to make a string. Open your fingers to leave it there.<br>Flick a fingertip across it to play. Pinch one end to retune it.</div>
<button id="go">Start camera</button><div id="msg"></div></div>
<script type="module">
const CDN='https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14';
const MODEL='https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task';
const $=s=>document.querySelector(s),video=$('video'),cv=$('canvas'),g=cv.getContext('2d');
// G, Ab, C, D, Eb from G3 to G6
const NOTES=[55,56,60,62,63,67,68,72,74,75,79,80,84,86,87,91];
const NAME={7:'G',8:'A♭',0:'C',2:'D',3:'E♭'},COL={7:'#ffe27a',8:'#c3b1ff',0:'#ff9ee6',2:'#d8ff7a',3:'#8ff4ff'};
const name=i=>NAME[NOTES[i]%12]+(Math.floor(NOTES[i]/12)-1),col=i=>COL[NOTES[i]%12];
const BONES=[[0,1],[1,2],[2,3],[3,4],[0,5],[5,6],[6,7],[7,8],[5,9],[9,10],[10,11],[11,12],[9,13],[13,14],[14,15],[15,16],[13,17],[0,17],[17,18],[18,19],[19,20]];
const dist=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y);
let W,H,tracker,hands=[],strings=[],sparks=[],lines=[],ac,out,cache={},uid=0,lastT=-1,fps=0,ms=0,lastDet=0,lastTip=0;
 
function resize(){const d=devicePixelRatio||1,w=W,h=H;W=innerWidth;H=innerHeight;cv.width=W*d;cv.height=H*d;g.setTransform(d,0,0,d,0,0);
  if(w)for(const s of strings)for(const p of s.e){p.x*=W/w;p.y*=H/h}}
addEventListener('resize',resize);resize();
 
function log(a,b,c='#9aa'){lines.push({a,b,c});if(lines.length>10)lines.shift()}
 
function buffer(i){ // plucked-string tone, built once per note
  if(cache[i])return cache[i];
  const sr=ac.sampleRate,n=Math.floor(sr*2.6),b=ac.createBuffer(1,n,sr),d=b.getChannelData(0),f=440*2**((NOTES[i]-69)/12);
  const amp=[1,.23,.17,.09,.06,.12,.14,.07,.035,.025,.055,.017],db=[18,21,25,35,42,50,70,75,80,85,90,95];
  amp.forEach((a,k)=>{const fk=f*(k+1);if(fk>sr*.45)return;const w=2*Math.PI*fk/sr,dec=10**(-db[k]/20/sr);let e=a*.45;
    for(let t=0;t<n;t++){d[t]+=e*Math.sin(w*t);e*=dec}});
  const atk=sr*.004,rel=sr*.3;
  for(let t=0;t<n;t++){if(t<atk)d[t]*=t/atk;if(t<sr*.006)d[t]+=(Math.random()-.5)*.12*(1-t/(sr*.006));if(t>n-rel)d[t]*=(n-t)/rel}
  return cache[i]=b;
}
function play(i,v){if(!ac)return;const s=ac.createBufferSource(),gn=ac.createGain();s.buffer=buffer(i);gn.gain.value=v;s.connect(gn).connect(out);s.start()}
 
const len=s=>dist(s.e[0],s.e[1]);
function pick(L,prev){const x=Math.max(0,Math.min(15,(.5*W-L)/(.028*W)));return prev!=null&&Math.abs(x-prev)<.7?prev:Math.round(x)}
function release(s){
  for(const h of hands)if(h.hold?.s===s){h.hold=null;h.free=false}
  s.held=false;const L=len(s);
  if(L<.05*W){strings=strings.filter(x=>x!==s);log('too short','→ removed');return}
  log(`let go, ${Math.round(L)} px`,`→ string ${strings.indexOf(s)+1} is ${name(s.n)}`);
}
 
function update(found,now){
  const s=Math.max(W/video.videoWidth,H/video.videoHeight),vw=video.videoWidth*s,vh=video.videoHeight*s;
  const list=found.map(lm=>lm.map(p=>({x:(W-vw)/2+(1-p.x)*vw,y:(H-vh)/2+p.y*vh,z:p.z*vw})));
  const old=[...hands],next=[];
  for(const p of list){
    let h=null,best=.3*Math.max(W,H);
    for(const o of old){const d=dist(o.p[0],p[0]);if(d<best){best=d;h=o}}
    if(h){old.splice(old.indexOf(h),1);h.prev=h.p;h.p=p;h.miss=0}
    else{h={id:++uid,p,prev:p,pinch:false,open:0,free:false,hold:null,miss:0};log('new hand, 21 points','→ follow it','#8f8')}
    next.push(h);
  }
  for(const o of old){if(++o.miss<5){o.prev=o.p;next.push(o)}else{if(o.hold)release(o.hold.s);log('hand left the picture','→ let it go','#fb8')}}
  hands=next;
  for(const h of hands){
    if(h.miss)continue;
    const p=h.p,d3=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y,a.z-b.z);
    h.gap=d3(p[4],p[8])/(d3(p[0],p[9])||1);
    h.at={x:(p[4].x+p[8].x)/2,y:(p[4].y+p[8].y)/2};
    if(!h.pinch&&h.gap<.27){
      h.pinch=true;h.free=true;h.open=0;log(`fingers touch, gap ${h.gap.toFixed(2)}`,'→ pinch','#8cf');
      let best=Math.max(28,.045*W);
      for(const st of strings)if(!st.held)st.e.forEach((q,end)=>{const d=dist(q,h.at);if(d<best){best=d;h.hold={s:st,end}}});
      if(h.hold)h.hold.s.held=true;
    }else if(h.pinch){
      h.open=h.gap>.42?h.open+1:0;
      if(h.open>1){h.pinch=false;h.free=false;if(h.hold)release(h.hold.s)}
    }
  }
  const free=hands.filter(h=>h.pinch&&h.free&&!h.hold&&!h.miss);
  if(free.length===2){
    const [a,b]=free;const st={e:[{...a.at},{...b.at}],held:true,hit:-9};st.n=pick(len(st));
    a.hold={s:st,end:0};b.hold={s:st,end:1};strings.push(st);if(strings.length>8)strings.shift();
    log('both hands pinch','→ pull a string','#8cf');play(st.n,.5);
  }
  for(const h of hands)if(h.hold&&!h.miss){
    const st=h.hold.s;st.e[h.hold.end]={...h.at};
    const n=pick(len(st),st.n);if(n!==st.n){st.n=n;play(n,.45)}
  }
  const dt=Math.max(.01,(now-lastDet)/1000);
  for(const h of hands){if(h.miss)continue;
    for(const t of [4,8,12,16,20]){
      const a=h.prev[t],b=h.p[t],speed=dist(a,b)/dt;
      if(speed<150||dist(a,b)>.35*W)continue;
      strings.forEach(st=>{
        if(hands.some(o=>o===h&&o.hold?.s===st))return;
        const [c,e]=st.e,rx=b.x-a.x,ry=b.y-a.y,sx=e.x-c.x,sy=e.y-c.y,den=rx*sy-ry*sx;
        if(!den)return;
        const u=((c.x-a.x)*sy-(c.y-a.y)*sx)/den,v=((c.x-a.x)*ry-(c.y-a.y)*rx)/den;
        if(u<0||u>1||v<0||v>1||now-(st.last||0)<90)return;
        st.last=now;st.hit=now/1000;play(st.n,Math.min(1,.3+speed/3500));
        log(`flick ${Math.round(speed)} px/s`,`→ play ${name(st.n)}`,col(st.n));
        for(let i=0;i<22;i++)sparks.push({x:c.x+sx*v,y:c.y+sy*v,vx:(Math.random()-.5)*260,vy:(Math.random()-.7)*260,l:1,c:col(st.n)});
      });
    }
  }
  if(sparks.length>400)sparks.splice(0,sparks.length-400);
  if(now-lastTip>900&&hands[0]?.gap!=null){lastTip=now;const h=hands[0];log(`index tip ${(h.p[8].x/W).toFixed(3)}, ${(h.p[8].y/H).toFixed(3)}`,`→ gap ${h.gap.toFixed(2)}`)}
}
 
function line(pts,c,w,a=1){g.globalAlpha=a;g.strokeStyle=c;g.lineWidth=w;g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.stroke();g.globalAlpha=1}
function draw(now,dt){
  g.fillStyle='#0d0e10';g.fillRect(0,0,W,H);
  if(video.videoWidth){const s=Math.max(W/video.videoWidth,H/video.videoHeight),vw=video.videoWidth*s,vh=video.videoHeight*s;
    g.save();g.translate(W,0);g.scale(-1,1);g.drawImage(video,(W-vw)/2,(H-vh)/2,vw,vh);g.restore()}
  g.lineCap='round';
  for(const h of hands){if(h.miss)continue;
    for(const [a,b] of BONES)line([h.p[a],h.p[b]],'#ff2b2b',2);
    g.fillStyle='#7dff3a';for(const p of h.p){g.beginPath();g.arc(p.x,p.y,4,0,7);g.fill()}}
  for(const st of strings){
    const [a,b]=st.e,L=len(st)||1,nx=-(b.y-a.y)/L,ny=(b.x-a.x)/L,age=now/1000-st.hit,A=age<2?16*Math.exp(-2.5*age):0,c=col(st.n);
    const curve=k=>Array.from({length:33},(_,i)=>{const u=i/32,o=k*Math.sin(Math.PI*u);return{x:a.x+(b.x-a.x)*u+nx*o,y:a.y+(b.y-a.y)*u+ny*o}});
    if(A>1){line(curve(A),c,1,.45);line(curve(-A),c,1,.45)}
    const main=curve(A*Math.sin(age*90));
    g.shadowColor=c;g.shadowBlur=16;line(main,c,6,.75);line(main,'#fff',2);g.shadowBlur=0;
    for(const p of st.e){g.strokeStyle='#fff';g.lineWidth=2;g.beginPath();g.arc(p.x,p.y,5,0,7);g.stroke()}
    if(st.held){g.fillStyle='#fff';g.font='bold 16px system-ui';g.textAlign='center';g.fillText(name(st.n),(a.x+b.x)/2,(a.y+b.y)/2-14)}
  }
  sparks=sparks.filter(p=>(p.l-=dt*1.1)>0);
  for(const p of sparks){p.vy+=420*dt;p.x+=p.vx*dt;p.y+=p.vy*dt;g.globalAlpha=p.l;g.fillStyle=p.c;g.fillRect(p.x,p.y,2.5,2.5)}
  g.globalAlpha=1;
}
function panel(){
  const n=hands.filter(h=>!h.miss).length,el=$('#panel');el.textContent='';
  const add=(t,c)=>{const d=document.createElement('div');d.textContent=t;d.style.color=c;el.append(d)};
  add(`live tracking        ${fps.toFixed(0)} fps  ${ms.toFixed(0)} ms`,'#8f8');
  add(`hands ${n}   points ${n*21}   strings ${strings.length}`,'#ffe27a');
  for(const l of lines)add(`> ${l.a.padEnd(28)}${l.b}`,l.c);
}
 
let prevFrame=performance.now(),lastPanel=0;
function loop(now){
  const dt=Math.min(.05,(now-prevFrame)/1000);prevFrame=now;
  if(video.readyState>=2&&video.currentTime!==lastT){
    lastT=video.currentTime;
    try{
      const t0=performance.now(),r=tracker.detectForVideo(video,t0);ms=performance.now()-t0;
      update(r.landmarks,t0);if(lastDet)fps=fps*.9+100/(t0-lastDet);lastDet=t0;
    }catch(e){console.error(e);log('tracking error',e.message,'#f66')}
  }
  draw(now,dt);
  if(now-lastPanel>120){lastPanel=now;panel()}
  requestAnimationFrame(loop);
}
 
$('#go').onclick=async()=>{
  const go=$('#go'),msg=$('#msg');go.disabled=true;
  try{
    if(!ac){ac=new AudioContext();out=ac.createDynamicsCompressor();const vol=ac.createGain();vol.gain.value=.7;out.connect(vol).connect(ac.destination)}
    ac.resume();
    msg.textContent='Allow the camera when asked…';
    if(!video.srcObject)video.srcObject=await navigator.mediaDevices.getUserMedia({video:{width:{ideal:1280},height:{ideal:720},facingMode:'user'},audio:false});
    await video.play();
    msg.textContent='Loading hand tracking (first time needs internet)…';
    const {FilesetResolver,HandLandmarker}=await import(CDN+'/vision_bundle.mjs');
    const files=await FilesetResolver.forVisionTasks(CDN+'/wasm');
    const make=delegate=>HandLandmarker.createFromOptions(files,{baseOptions:{modelAssetPath:MODEL,delegate},runningMode:'VIDEO',numHands:2,minHandDetectionConfidence:.6,minHandPresenceConfidence:.5,minTrackingConfidence:.5});
    tracker=await make('GPU').catch(()=>make('CPU'));
    $('#start').remove();requestAnimationFrame(loop);
  }catch(e){
    go.disabled=false;
    const cam=!video.srcObject,n=e?.name;
    msg.textContent=
      !navigator.mediaDevices?'Opened this way, the browser hides the camera. Use an https link, or open the file in Chrome on a computer.':
      cam&&(n==='SecurityError'||(n==='NotAllowedError'&&self!==top))?'This preview cannot use the camera, even if you have allowed it. Open the file directly in Chrome.':
      cam&&n==='NotAllowedError'?(`Camera blocked (${e.message}). Check the camera permission for this page and in your device settings.`):
      cam&&n==='NotFoundError'?'No camera found on this device.':
      cam&&n==='NotReadableError'?'The camera is busy. Close other apps or tabs that use it, then try again.':
      `Could not start: ${e?.message||e}. Check your internet and use Chrome or Edge.`;
  }
};
const drop=list=>{for(const h of hands)if(list.includes(h.hold?.s)){h.hold=null;h.free=false}strings=strings.filter(s=>!list.includes(s))};
$('#undo').onclick=()=>drop(strings.slice(-1));
$('#clear').onclick=()=>drop([...strings]);
addEventListener('keydown',e=>{if(e.key==='c')drop([...strings]);if(e.key==='z')drop(strings.slice(-1))});
</script></body></html>
 
