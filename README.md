<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Chemicle: organic synthesis game</title>
<meta name="claude:search" content="Chemicle is a daily puzzle game about organic synthesis. Players pick reagents to turn a starting molecule into a target molecule, one valid reaction at a time with no step limit. Fewer steps is better, and a bar chart shows how many players finished in 1, 2, 3 or more steps. Similar to a chemistry version of a word ladder.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;800&family=Instrument+Sans:wght@400;600&display=swap">
<style>
:root{--bg:#E9EEF1;--panel:#F8FAFB;--ink:#14202B;--mute:#566774;--line:#B7C4CD;--acc:#C2255C;--blue:#245C99;--ok:#1B7F5A;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0F171D;--panel:#17222B;--ink:#E6EDF1;--mute:#93A4B0;--line:#2D3C47;--acc:#F06595;--blue:#74A7E0;--ok:#4CC38F;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0F171D;--panel:#17222B;--ink:#E6EDF1;--mute:#93A4B0;--line:#2D3C47;--acc:#F06595;--blue:#74A7E0;--ok:#4CC38F;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Instrument Sans",system-ui,sans-serif}
main{max-width:860px;margin:0 auto;padding:28px 18px 48px}
h1{font:800 clamp(2rem,6vw,3.2rem)/1 "Bricolage Grotesque",system-ui,sans-serif;margin:0 0 8px;letter-spacing:-.02em}
h2{font:600 1.1rem "Bricolage Grotesque",system-ui,sans-serif;margin:28px 0 10px}
p{margin:0;color:var(--mute);max-width:62ch}
.bar{display:flex;gap:12px;align-items:center;flex-wrap:wrap;margin:22px 0 14px}
select,button{font:inherit;color:var(--ink)}
select{background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:8px 10px;max-width:100%}
.count{margin-left:auto;font-weight:600}
.count b{font:800 1.6rem "Bricolage Grotesque",system-ui,sans-serif;color:var(--acc)}
#scheme{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:22px 16px;display:flex;flex-wrap:wrap;align-items:flex-end;gap:10px 0;overflow-x:auto}
.mol{border:2px solid var(--line);border-radius:8px;padding:8px 12px;text-align:center;min-width:110px}
.mol strong{display:block;font-weight:600}
.mol span{color:var(--mute);font-size:.9rem}
.mol svg{display:block;margin:2px auto 6px;stroke:currentColor;stroke-width:1.6;stroke-linecap:round;fill:none;overflow:visible;max-width:100%}
.mol svg text{fill:currentColor;stroke:none;font:600 14px "Instrument Sans",system-ui,sans-serif;text-anchor:middle}
.mol.start{border-color:var(--blue)}
.mol.goal{border:2px dashed var(--acc)}
.mol.hit{border-style:solid;background:color-mix(in srgb,var(--ok) 16%,transparent);border-color:var(--ok)}
.arr{display:flex;flex-direction:column;align-items:center;justify-content:flex-end;min-width:96px;max-width:150px;padding:0 6px 14px;font-size:.82rem;color:var(--blue);text-align:center;line-height:1.2}
.arr i{display:block;width:100%;height:2px;background:var(--blue);margin-top:5px;position:relative}
.arr i::after{content:"";position:absolute;right:-1px;top:-4px;border:5px solid transparent;border-left:8px solid var(--blue);border-right:0}
.arr.q{color:var(--mute)}.arr.q i{background:var(--line)}.arr.q i::after{border-left-color:var(--line)}
#msg{min-height:1.6em;margin:12px 0 0;color:var(--acc);font-weight:600}
#reag{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:8px}
#reag button{background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:9px 10px;text-align:left;cursor:pointer}
#reag button:hover:not(:disabled){border-color:var(--blue)}
#reag button:disabled{opacity:.45;cursor:default}
.ctl{display:flex;gap:8px;margin-top:12px}
.ctl button,.cta{background:none;border:1px solid var(--line);border-radius:6px;padding:7px 12px;cursor:pointer}
.cta{background:var(--acc);border-color:var(--acc);color:#fff;font-weight:600}
#in{flex:1;min-width:0;background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:9px 12px;font:inherit;color:var(--ink)}
:focus-visible{outline:3px solid var(--blue);outline-offset:2px}
#res{display:none;background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:18px;margin-top:22px}
#res h2{margin-top:0;font-size:1.5rem}
#hist{display:flex;align-items:flex-end;gap:8px;height:160px;margin:16px 0 4px;overflow-x:auto}
.col{flex:1 0 34px;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;height:100%;font-size:.85rem}
.col div{width:100%;background:var(--line);border-radius:4px 4px 0 0;min-height:2px}
.col.me div{background:var(--acc)}.col.best div{outline:2px solid var(--ok)}
.axis{display:flex;gap:8px;overflow-x:auto}.axis span{flex:1 0 34px;text-align:center;font-size:.85rem;color:var(--mute)}
.note{font-size:.88rem;margin-top:10px}
@media (prefers-reduced-motion:no-preference){.mol.hit{transition:background .3s}}
</style>
</head>
<body>
<main>
<h1>Chemicle</h1>
<p>One puzzle a day. Turn the first molecule into the last one by typing the reagents and conditions for each step, as you would write them over a reaction arrow. Near misses are autocorrected. Only reactions that really work count, and you can take as many steps as you need, but fewer is better.</p>
<div class="bar"><strong>Puzzle <span id="pn"></span></strong><div class="count">Steps <b id="n">0</b></div></div>
<div id="scheme" aria-live="polite"></div>
<div id="msg" role="status"></div>
<h2>Next step</h2>
<div class="ctl" style="margin-top:0"><input id="in" type="text" placeholder="Type the reagents and conditions" autocomplete="off" autocapitalize="off" spellcheck="false" aria-label="Reagents and conditions"><button class="cta" id="go">Add step</button></div>
<div class="ctl"><button id="reset">Start over</button></div>
<section id="res" aria-live="polite">
<h2 id="rt"></h2><p id="rs"></p>
<h2 style="font-size:1rem">How many steps players took today</h2>
<div id="hist"></div><div class="axis" id="axis"></div>
<p class="note" id="rn"></p>
<div class="ctl"><button class="cta" id="share">Copy result</button></div><p class="note" id="cd"></p>
</section>
<p class="note" style="margin-top:28px">Reactions use a simplified textbook set. Each reagent set is a single step from one molecule to the next.</p>
</main>
<script>
const M={ethane:['Ethane','CH₃CH₃'],bromoethane:['Bromoethane','CH₃CH₂Br'],ethanol:['Ethanol','CH₃CH₂OH'],ethene:['Ethene','CH₂=CH₂'],ethyne:['Ethyne','HC≡CH'],acetaldehyde:['Ethanal','CH₃CHO'],aceticacid:['Ethanoic acid','CH₃COOH'],etoac:['Ethyl ethanoate','CH₃COOCH₂CH₃'],acyl:['Ethanoyl chloride','CH₃COCl'],amide:['Ethanamide','CH₃CONH₂'],etnh2:['Ethylamine','CH₃CH₂NH₂'],dbe:['1,2-Dibromoethane','BrCH₂CH₂Br'],glycol:['Ethane-1,2-diol','HOCH₂CH₂OH'],nitrile:['Propanenitrile','CH₃CH₂CN'],propacid:['Propanoic acid','CH₃CH₂COOH'],propamine:['Propylamine','CH₃CH₂CH₂NH₂'],ether:['Diethyl ether','CH₃CH₂OCH₂CH₃']};
const R={
brhv:['Br₂, light','br2 hv','br2 uv','bromine light','bromine uv'],
br2:['Br₂, CCl₄ (dark)','br2','bromine','br2 dark','br2 ch2cl2'],
hbr:['HBr','hydrogen bromide'],
h2pd:['H₂, Pd/C','h2 pd','h2 pt','h2 ni','h2 pt/c','hydrogen pd'],
naoh:['NaOH(aq), heat','naoh','koh aq','hydroxide','naoh h2o'],
h2so4:['conc. H₂SO₄, 170 °C','h2so4','h3po4','al2o3','sulfuric acid'],
pcc:['PCC','pyridinium chlorochromate','dmp','swern'],
dichr:['K₂Cr₂O₇, H₂SO₄, reflux','k2cr2o7','cro3 h2so4','jones','kmno4 h2so4','kmno4 h+'],
nabh4:['NaBH₄','sodium borohydride'],
socl2:['SOCl₂','thionyl chloride','pcl5','pcl3','oxalyl chloride'],
fischer:['EtOH, H₂SO₄ cat.','etoh h+','ethanol h2so4','ch3ch2oh h2so4','ethanol acid','etoh acid'],
pyr:['EtOH, pyridine','ethanol pyridine','etoh et3n','ethanol et3n'],
nh3:['NH₃','ammonia'],
lah:['LiAlH₄, then H₂O','lialh4','lah','lialh4 ether','lialh4 thf','lialh4 h3o+','lialh4 h2o'],
h3o:['H₃O⁺, heat','h3o+','h+ h2o','hcl h2o','acid hydrolysis'],
kcn:['KCN, EtOH','nacn','cn-','kcn','potassium cyanide'],
naoet:['NaOEt, EtOH','naoet','sodium ethoxide','ch3ch2ona','etona','etoh na'],
nanh2:['NaNH₂ (2 equiv.)','nanh2','2 nanh2','nanh2 nh3','sodium amide'],
lindlar:['H₂, Lindlar catalyst','lindlar','h2 pd baso4 quinoline','h2 pd caco3'],
hg:['H₂O, HgSO₄, H₂SO₄','hgso4','h2o hg2+','hg2+ h3o+','hgso4 h2so4'],
naohh3o:['NaOH(aq), then H₃O⁺','naoh h3o+','naoh hcl','naoh h+','naoh then acid'],
kmno4:['cold dilute KMnO₄','kmno4','cold kmno4','oso4','oso4 nmo','kmno4 oh- cold'],
kotbu:['KOtBu, tBuOH','kotbu','tbuok','t-buok','ktbuo','tert-butoxide','tert butoxide','potassium tert-butoxide','potassium tert butoxide','tert-butyl','tert butyl'],
koh:['KOH, EtOH, heat','koh etoh','alcoholic koh','ethanolic koh','koh ethanol','naoh etoh','koh alcohol'],
hyd:['H₂O, H₂SO₄ (cat.)','h2o h3po4','hydration','steam h3po4'],
pbr3:['PBr₃','phosphorus tribromide'],
h2o:['H₂O','water']};
const E=`ethane>brhv>bromoethane ethene>h2pd>ethane ethene>hbr>bromoethane ethene>br2>dbe ethene>kmno4>glycol bromoethane>naoh>ethanol bromoethane>kcn>nitrile bromoethane>nh3>etnh2 bromoethane>naoet>ether ethanol>h2so4>ethene ethanol>pcc>acetaldehyde ethanol>dichr>aceticacid acetaldehyde>nabh4>ethanol acetaldehyde>dichr>aceticacid aceticacid>socl2>acyl aceticacid>fischer>etoac acyl>nh3>amide acyl>pyr>etoac amide>lah>etnh2 amide>h3o>aceticacid etoac>lah>ethanol etoac>naohh3o>aceticacid dbe>nanh2>ethyne ethyne>lindlar>ethene ethyne>hg>acetaldehyde nitrile>h3o>propacid nitrile>lah>propamine bromoethane>kotbu>ethene bromoethane>koh>ethene ethyne>h2pd>ethane ethene>hyd>ethanol ethanol>hbr>bromoethane ethanol>pbr3>bromoethane acetaldehyde>h2pd>ethanol aceticacid>lah>ethanol acyl>lah>ethanol acyl>h2o>aceticacid ether>hbr>bromoethane nitrile>hyd>propacid amide>hyd>aceticacid`.split(' ');
const adj={};E.forEach(e=>{const[a,r,b]=e.split('>');(adj[a]=adj[a]||[]).push({r,to:b})});
function bfs(a,b){const q=[[a,[]]],seen=new Set([a]);while(q.length){const[n,p]=q.shift();if(n===b)return p;for(const x of adj[n]||[])if(!seen.has(x.to)){seen.add(x.to);q.push([x.to,p.concat([{from:n,r:x.r,to:x.to}])])}}return null}
const $=s=>document.querySelector(s);
const STOP=new Set('then and aq dilute dil conc concentrated heat reflux excess equiv equivalents cat catalyst solvent in with'.split(' '));
function nz(s){return s.toLowerCase().replace(/[₀-₉]/g,c=>'₀₁₂₃₄₅₆₇₈₉'.indexOf(c)).replace(/⁺/g,'+').replace(/⁻/g,'-').split(/[^a-z0-9+\-]+/).filter(t=>t&&!STOP.has(t)).sort().join(' ')}
const IDX=[];Object.keys(R).forEach(k=>R[k].forEach(s=>IDX.push([nz(s),k])));
function lev(a,b){const m=a.length,n=b.length;let p=Array.from({length:n+1},(_,j)=>j);for(let i=1;i<=m;i++){const c=[i];for(let j=1;j<=n;j++)c[j]=Math.min(p[j]+1,c[j-1]+1,p[j-1]+(a[i-1]===b[j-1]?0:1));p=c}return p[n]}
function match(v){const t=nz(v);if(!t)return null;let best=99,ks=new Set();
 IDX.forEach(([s,k])=>{const d=lev(t,s);if(d<best){best=d;ks=new Set([k])}else if(d===best)ks.add(k)});
 const thr=t.length<=5?1:t.length<=12?2:3;
 return best<=thr&&ks.size===1?{k:[...ks][0],exact:best===0}:null}
const keys=Object.keys(M),P=[];
keys.forEach(a=>keys.forEach(b=>{if(a!==b){const p=bfs(a,b);if(p&&p.length>=2&&p.length<=6)P.push([a,b])}}));
let sd=20261229;const rnd=()=>{sd=(sd+0x6D2B79F5)|0;let t=Math.imul(sd^sd>>>15,1|sd);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296};
for(let i=P.length-1;i>0;i--){const j=Math.floor(rnd()*(i+1));[P[i],P[j]]=[P[j],P[i]]}
const d0=new Date(),DAY=Math.floor(Date.UTC(d0.getFullYear(),d0.getMonth(),d0.getDate())/864e5),N=DAY-Math.floor(Date.UTC(2026,11,29)/864e5)+1;
const[A,B]=P[((N-1)%P.length+P.length)%P.length];
const cid='d'+N,SKEY='sr-'+N;
let chain=[],done=false,db=null,shared=null,mine=[],tm=null;
const nm=k=>M[k][0];
function el(t,c,x){const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e}
const X=26,Y=15,L3=30/26;
const SK={
ethane:[[[null,0,0],[null,1,1]],[[0,1,1]]],
ethene:[[[null,0,0],[null,1,1]],[[0,1,2]]],
ethyne:[[['H',0,0],[null,L3,0],[null,2*L3,0],['H',3*L3,0]],[[0,1,1],[1,2,3],[2,3,1]]],
bromoethane:[[[null,0,1],[null,1,0],['Br',2,1]],[[0,1,1],[1,2,1]]],
ethanol:[[[null,0,1],[null,1,0],['OH',2,1]],[[0,1,1],[1,2,1]]],
etnh2:[[[null,0,1],[null,1,0],['NH₂',2,1]],[[0,1,1],[1,2,1]]],
acetaldehyde:[[[null,0,1],[null,1,0],['O',1,-2],['H',2,1]],[[0,1,1],[1,2,2],[1,3,1]]],
aceticacid:[[[null,0,1],[null,1,0],['O',1,-2],['OH',2,1]],[[0,1,1],[1,2,2],[1,3,1]]],
acyl:[[[null,0,1],[null,1,0],['O',1,-2],['Cl',2,1]],[[0,1,1],[1,2,2],[1,3,1]]],
amide:[[[null,0,1],[null,1,0],['O',1,-2],['NH₂',2,1]],[[0,1,1],[1,2,2],[1,3,1]]],
etoac:[[[null,0,1],[null,1,0],['O',1,-2],['O',2,1],[null,3,0],[null,4,1]],[[0,1,1],[1,2,2],[1,3,1],[3,4,1],[4,5,1]]],
dbe:[[['Br',0,1],[null,1,0],[null,2,1],['Br',3,0]],[[0,1,1],[1,2,1],[2,3,1]]],
glycol:[[['HO',0,1],[null,1,0],[null,2,1],['OH',3,0]],[[0,1,1],[1,2,1],[2,3,1]]],
nitrile:[[[null,0,1],[null,1,0],[null,2,1],['N',3,2]],[[0,1,1],[1,2,1],[2,3,3]]],
propacid:[[[null,0,1],[null,1,0],[null,2,1],['O',2,3],['OH',3,0]],[[0,1,1],[1,2,1],[2,3,2],[2,4,1]]],
propamine:[[[null,0,1],[null,1,0],[null,2,1],['NH₂',3,0]],[[0,1,1],[1,2,1],[2,3,1]]],
ether:[[[null,0,1],[null,1,0],['O',2,1],[null,3,0],[null,4,1]],[[0,1,1],[1,2,1],[2,3,1],[3,4,1]]]};
function skel(k){
 const[at,bd]=SK[k],P=at.map(a=>[a[1]*X,a[2]*Y]),NS='http://www.w3.org/2000/svg';
 const xs=P.map(p=>p[0]),ys=P.map(p=>p[1]),pad=16,x0=Math.min(...xs)-pad,y0=Math.min(...ys)-pad,w=Math.max(...xs)-x0+pad,h=Math.max(...ys)-y0+pad;
 const s=document.createElementNS(NS,'svg');
 s.setAttribute('viewBox',x0+' '+y0+' '+w+' '+h);s.setAttribute('width',w);s.setAttribute('height',h);s.setAttribute('role','img');s.setAttribute('aria-label','Line-angle structure of '+M[k][0]);
 bd.forEach(([i,j,o])=>{let[x1,y1]=P[i],[x2,y2]=P[j];const dx=x2-x1,dy=y2-y1,L=Math.hypot(dx,dy),ux=dx/L,uy=dy/L;
  if(at[i][0]){x1+=ux*10;y1+=uy*10}if(at[j][0]){x2-=ux*10;y2-=uy*10}
  const nx=-uy,ny=ux;(o===1?[0]:o===2?[-2.5,2.5]:[-4,0,4]).forEach(f=>{const l=document.createElementNS(NS,'line');
   [['x1',x1+nx*f],['y1',y1+ny*f],['x2',x2+nx*f],['y2',y2+ny*f]].forEach(([a,v])=>l.setAttribute(a,v));s.append(l)})});
 at.forEach((a,i)=>{if(a[0]){const t=document.createElementNS(NS,'text');t.setAttribute('x',P[i][0]);t.setAttribute('y',P[i][1]+5);t.textContent=a[0];s.append(t)}});
 return s}
function chip(k,c){const d=el('div','mol '+c);d.append(skel(k),el('strong',0,M[k][0]),el('span',0,M[k][1]));return d}
function arrow(t,q){const d=el('div','arr'+(q?' q':''),t);d.append(el('i'));return d}
function say(t,info){const m=$('#msg');m.textContent=t;m.style.color=info?'var(--blue)':''}
function cur(){return chain.length?chain[chain.length-1].to:A}
function save(){try{localStorage.setItem(SKEY,JSON.stringify({chain,done}))}catch(e){}}
function draw(){
 const sc=$('#scheme');sc.replaceChildren(chip(A,'start'));
 chain.forEach(s=>sc.append(arrow(R[s.r][0]),chip(s.to,s.to===B?'goal hit':'')));
 if(!done)sc.append(arrow('?',1),chip(B,'goal'));
 $('#n').textContent=chain.length;$('#reset').disabled=!chain.length||done;$('#in').disabled=done;$('#go').disabled=done;
}
function go(){
 if(done)return;const inp=$('#in'),v=inp.value.trim();if(!v)return;
 const m=match(v);
 if(!m){say('Not recognized. Check the spelling or try different reagents.');return}
 const c=cur(),hit=(adj[c]||[]).find(x=>x.r===m.k),rd=m.exact?'':'Read as '+R[m.k][0]+'. ';
 if(!hit){say(rd+'No reaction: '+R[m.k][0]+' will not react with '+nm(c)+' under these conditions.');return}
 say(rd,1);inp.value='';chain.push({r:m.k,to:hit.to});
 if(hit.to===B){done=true;finish()}
 save();draw();
}
function finish(){
 const rec={c:cid,s:chain.length,t:Date.now()};mine.push(rec);
 if(db){try{db.doc('runs/'+Math.random().toString(36).slice(2)+Date.now().toString(36)).set(rec).catch(()=>{})}catch(e){}}
 showRes();
}
function showRes(){
 const best=bfs(A,B),n=chain.length,o=best.length;
 $('#res').style.display='block';
 $('#rt').textContent=n===o?'Shortest route. '+n+(n===1?' step.':' steps.'):'Done in '+n+(n===1?' step.':' steps.');
 $('#rs').textContent=n===o?'No one can do this in fewer steps.':'The shortest route takes '+o+(o===1?' step: ':' steps: ')+best.map(s=>R[s.r][0]+' → '+nm(s.to)).join(', then ')+'.';
 hist();tick();
}
function hist(){
 if(!done)return;
 const rows=(shared||mine).filter(r=>r&&r.c===cid&&Number.isInteger(r.s)&&r.s>0);
 const o=bfs(A,B).length,n=chain.length;
 const mx=Math.min(30,Math.max(o,n,...rows.map(r=>r.s)));
 const cnt=Array(mx+1).fill(0);rows.forEach(r=>{if(r.s<=mx)cnt[r.s]++});
 const top=Math.max(1,...cnt),h=$('#hist'),ax=$('#axis');h.replaceChildren();ax.replaceChildren();
 for(let i=1;i<=mx;i++){
  const c=el('div','col'+(i===n?' me':'')+(i===o?' best':''));
  const b=el('div');b.style.height=Math.round(cnt[i]/top*120)+'px';
  c.append(el('span',0,cnt[i]),b);h.append(c);ax.append(el('span',0,i));
 }
 $('#rn').textContent=(shared?rows.length+' players have finished today\'s puzzle.':'Showing only your result. Shared totals are not available here.')+' Pink is your result and the green outline is the shortest route.';
}
function tick(){const d=new Date(),ms=new Date(d.getFullYear(),d.getMonth(),d.getDate()+1)-d,p=v=>String(v).padStart(2,'0');
 $('#cd').textContent='Next puzzle in '+p(Math.floor(ms/36e5))+':'+p(Math.floor(ms/6e4)%60)+':'+p(Math.floor(ms/1e3)%60)}
$('#pn').textContent='#'+N;
try{const s=JSON.parse(localStorage.getItem(SKEY));
 if(s&&Array.isArray(s.chain)){let c=A,ok=true;const ch=[];
  for(const x of s.chain){const h=(adj[c]||[]).find(y=>y.r===x.r);if(!h){ok=false;break}ch.push({r:x.r,to:h.to});c=h.to}
  if(ok){chain=ch;done=!!s.done&&c===B}}}catch(e){}
$('#go').onclick=go;
$('#in').onkeydown=e=>{if(e.key==='Enter')go()};
$('#reset').onclick=()=>{if(!done){chain=[];say('');save();draw()}};
$('#share').onclick=async()=>{const o=bfs(A,B).length,t='Chemicle #'+N+'\n'+chain.length+' steps (shortest: '+o+')\n'+'🟩'.repeat(Math.min(chain.length,20));
 try{await navigator.clipboard.writeText(t);$('#share').textContent='Copied'}catch(e){$('#rn').textContent=t.replace(/\n/g,' | ')}};
draw();
if(done){mine.push({c:cid,s:chain.length});showRes()}
setInterval(()=>{if(done)tick()},1000);
try{
 tm=setTimeout(()=>{shared=null;hist()},10000);
 claude.use('db').then(d=>{
  db=d;if(!d){clearTimeout(tm);return}
  d.collection('runs').onSnapshot(s=>{clearTimeout(tm);shared=s.docs.map(x=>x.data());hist()},()=>{clearTimeout(tm);shared=null;hist()});
 }).catch(()=>{clearTimeout(tm)});
}catch(e){}
</script>
</body>
</html>
