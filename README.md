<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<title>Wörterbuch Englisch ⇄ Deutsch</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#faf8f5;--card:#fff;--text:#1f1d1a;--muted:#6f6a63;--accent:#c2410c;--ok:#15803d;--line:#e7e2da;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#171513;--card:#211e1b;--text:#f1ede7;--muted:#a39d94;--accent:#fb923c;--ok:#4ade80;--line:#38332e;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#171513;--card:#211e1b;--text:#f1ede7;--muted:#a39d94;--accent:#fb923c;--ok:#4ade80;--line:#38332e;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--text);font:17px/1.5 Georgia,"Times New Roman",serif}
main{max-width:560px;margin:0 auto;padding:20px 16px 48px}
h1{font-size:1.5rem;margin:0 0 14px}
nav{display:flex;gap:6px;margin-bottom:18px}
nav button{flex:1;font-size:14px;padding:9px 6px}
nav button.on{background:var(--accent);border-color:var(--accent);color:#fff}
.bar{display:flex;align-items:center;gap:8px;margin-bottom:12px;font:600 14px system-ui,sans-serif}
.lang{flex:1;text-align:center;padding:10px;border:1px solid var(--line);border-radius:10px;background:var(--card)}
button{font:600 16px system-ui,sans-serif;cursor:pointer;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--text);padding:10px 14px}
button.go{background:var(--accent);border-color:var(--accent);color:#fff;width:100%;margin-top:10px;padding:13px}
button:disabled{opacity:.6;cursor:wait}
textarea{width:100%;box-sizing:border-box;min-height:96px;padding:12px;border:1px solid var(--line);border-radius:12px;background:var(--card);color:var(--text);font:18px/1.4 Georgia,serif;resize:vertical}
.res{margin-top:20px;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px}
.main{font-size:1.5rem;font-weight:700;color:var(--accent);margin:0}
.tag{font:13px system-ui,sans-serif;color:var(--muted);margin:2px 0 10px}
.alt{margin:8px 0;font-family:system-ui,sans-serif;font-size:15px}
.ex{margin-top:12px;padding-top:12px;border-top:1px solid var(--line);font-size:15px}
.ex i{color:var(--muted)}
.err{color:#b91c1c;font:15px system-ui,sans-serif}
.save{margin-top:12px;width:100%}
.row{display:flex;align-items:center;gap:10px;background:var(--card);border:1px solid var(--line);border-radius:12px;padding:10px 12px;margin-bottom:8px}
.row .t{flex:1}.row .t small{display:block;color:var(--muted);font:13px system-ui,sans-serif}
.row button{padding:6px 10px;font-size:14px;color:var(--muted)}
.muted{color:var(--muted);font:15px system-ui,sans-serif}
.actions{display:flex;gap:8px;margin-bottom:14px;flex-wrap:wrap}
.actions button{font-size:13px;padding:7px 12px}
.fc{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:28px 18px;text-align:center;margin-top:12px}
.fc .lab{font:600 12px system-ui,sans-serif;letter-spacing:.06em;text-transform:uppercase;color:var(--muted)}
.fc .term{font-size:2rem;font-weight:700;margin:8px 0}
.fc .ans{font-size:1.6rem;font-weight:700;color:var(--accent);margin-top:14px}
.spk{padding:5px 10px;font-size:13px;margin:4px 0}
#spkmsg{position:fixed;left:12px;right:12px;bottom:calc(12px + env(safe-area-inset-bottom,0px));margin:0;background:var(--card);border:1px solid var(--line);border-radius:10px;padding:10px 12px;z-index:5}
#spkmsg:empty{display:none}
.two{display:flex;gap:8px;margin-top:16px}.two button{flex:1;padding:13px}
.two .yes{background:var(--ok);border-color:var(--ok);color:#fff}
</style>
</head>
<body>
<main>
<h1>Wörterbuch EN ⇄ DE</h1>
<nav><button id="t-tr" class="on">Übersetzen</button><button id="t-list">Vokabeln</button><button id="t-train">Üben</button></nav>

<section id="v-tr">
<div class="bar"><div class="lang" id="from">Auto</div><button id="swap" title="Richtung erzwingen">⇄</button><div class="lang" id="to">Auto</div></div>
<textarea id="in" placeholder="z. B. serendipity oder Fernweh" autocomplete="off"></textarea>
<button class="go" id="go">Übersetzen</button>
<div id="out"></div>
</section>

<section id="v-list" hidden><div id="list"></div></section>
<section id="v-train" hidden><div id="train"></div></section>
<p id="spkmsg" class="muted" role="status"></p>
</main>
<script>
const $=id=>document.getElementById(id);
function el(tag,cls,text,parent){const d=document.createElement(tag);if(cls)d.className=cls;if(text!=null)d.textContent=text;if(parent)parent.appendChild(d);return d}

/* ---------- Speicher (lokal im Browser via localStorage) ---------- */
let vocab=[];
try{vocab=JSON.parse(localStorage.getItem("vocab")||"[]")}catch(e){vocab=[]}
vocab.forEach(v=>v.id=String(v.id));
const newId=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,8);
function persist(){try{localStorage.setItem("vocab",JSON.stringify(vocab))}catch(e){}}
function store(v){persist()}
function unstore(v){persist()}

/* ---------- Aussprache über die Sprachausgabe des Browsers ---------- */
const canSpeak="speechSynthesis" in window;
let voices=[];
function loadVoices(){try{voices=speechSynthesis.getVoices()}catch(e){}}
if(canSpeak){loadVoices();try{speechSynthesis.addEventListener("voiceschanged",loadVoices)}catch(e){}}
function note(t){const n=$("spkmsg");if(n)n.textContent=t}
function say(text,lang){
  try{
    loadVoices();
    const u=new SpeechSynthesisUtterance(text);
    u.lang=lang==="en"?"en-US":"de-DE";u.rate=.9;u.volume=1;
    const v=voices.find(x=>x.lang.replace("_","-").toLowerCase()===u.lang.toLowerCase())||voices.find(x=>x.lang.toLowerCase().startsWith(lang));
    if(v)u.voice=v;
    u.onstart=()=>note("Wiedergabe läuft"+(v?" ("+v.name+")":"")+" …");
    u.onend=()=>note("");
    u.onerror=e=>{if(e.error!=="canceled"&&e.error!=="interrupted")note("Sprachausgabe fehlgeschlagen ("+(e.error||"unbekannt")+").")};
    if(speechSynthesis.speaking||speechSynthesis.pending)speechSynthesis.cancel();
    setTimeout(()=>{try{speechSynthesis.resume();speechSynthesis.speak(u)}catch(e){note("Sprachausgabe nicht verfügbar.")}},80);
  }catch(e){note("Sprachausgabe nicht verfügbar.")}
}
function spk(parent,text,lang,label){if(!canSpeak)return;const b=el("button","spk",label||"🔊",parent);b.title="Aussprache";b.onclick=()=>say(text,lang);return b}

/* ---------- Tabs ---------- */
function tab(n){
  for(const k of ["tr","list","train"]){$("v-"+k).hidden=k!==n;$("t-"+k).classList.toggle("on",k===n)}
  if(n==="list")renderList(); if(n==="train")nextCard();
}
["tr","list","train"].forEach(k=>$("t-"+k).onclick=()=>tab(k));
function counter(){$("t-list").textContent="Vokabeln ("+vocab.length+")"}
counter();

/* ---------- Einfache Spracherkennung (DE vs. EN) für "Auto" ---------- */
function detectLang(text){
  if(/[äöüßÄÖÜ]/.test(text)) return "de";
  const deWords = /\b(der|die|das|und|ist|ein|eine|nicht|ich|du|es|wir|ihr|sie|mit|für|von|auf|zu|in|über|fernweh|schadenfreude|zeitgeist|hallo|guten|danke|bitte)\b/i;
  if(deWords.test(text)) return "de";
  return "en";
}

/* ---------- Übersetzen (MyMemory Public API) ---------- */
let forced=null,last=null;
function labels(src){const n={en:"Englisch",de:"Deutsch"};$("from").textContent=src?n[src]:"Auto";$("to").textContent=src?n[src==="en"?"de":"en"]:"Auto"}
$("swap").onclick=()=>{forced=forced==="en"?"de":forced==="de"?null:"en";labels(forced)};

async function run(){
  const text=$("in").value.trim(); if(!text)return;
  const out=$("out");out.textContent="";
  const btn=$("go");btn.disabled=true;btn.textContent="Übersetze …";
  try{
    const src = forced || detectLang(text);
    const dst = src === "en" ? "de" : "en";
    const url = `https://api.mymemory.translated.net/get?q=${encodeURIComponent(text)}&langpair=${src}|${dst}`;
    const res = await fetch(url);
    if(!res.ok) throw new Error("Netzwerkfehler");
    const data = await res.json();
    const best = data?.responseData?.translatedText || "";
    if(!best) throw new Error("Keine Übersetzung gefunden.");

    // Alternative Übersetzungen aus matches extrahieren
    const alts = [];
    if(Array.isArray(data.matches)){
      for(const m of data.matches){
        const t = (m.translation || "").trim();
        if(t && t.toLowerCase() !== best.toLowerCase() && !alts.some(a => a.toLowerCase() === t.toLowerCase())){
          alts.push(t);
          if(alts.length >= 4) break;
        }
      }
    }

    labels(src);
    last={en:src==="en"?text:best,de:src==="de"?text:best,pos:"",ex:null};
    const box=el("div","res",null,out);
    el("div","main",best,box);
    spk(box,best,dst,"🔊 Aussprache");
    el("div","tag",src==="en"?"Englisch → Deutsch":"Deutsch → Englisch",box);
    if(alts.length) el("div","alt","Auch: "+alts.join(", "),box);
    el("div","alt","Tipp: Klicke oben auf ⇄, falls die Sprache falsch erkannt wurde.",box).style.color="var(--muted)";

    const sv=el("button","save","",box);
    const have=()=>vocab.some(v=>v.en.toLowerCase()===last.en.toLowerCase()&&v.de.toLowerCase()===last.de.toLowerCase());
    const upd=()=>{sv.textContent=have()?"✓ Gespeichert":"＋ In Vokabeln speichern";sv.disabled=have()};
    upd();
    sv.onclick=()=>{if(have())return;const v={id:newId(),...last,box:0};vocab.push(v);store(v);counter();upd()};
  }catch(e){
    el("div","err","Das hat leider nicht geklappt. Prüfe deine Internetverbindung und versuche es erneut.",out);
  }finally{btn.disabled=false;btn.textContent="Übersetzen"}
}
$("go").onclick=run;
$("in").addEventListener("keydown",e=>{if(e.key==="Enter"&&!e.shiftKey){e.preventDefault();run()}});

/* ---------- Vokabelliste inkl. Export / Import ---------- */
function exportVocab(){
  const blob=new Blob([JSON.stringify(vocab,null,2)],{type:"application/json"});
  const a=document.createElement("a");
  a.href=URL.createObjectURL(blob);
  a.download="vokabeln-en-de.json";
  a.click();
  URL.revokeObjectURL(a.href);
}
function importVocab(file){
  const reader=new FileReader();
  reader.onload=e=>{
    try{
      const arr=JSON.parse(e.target.result);
      if(!Array.isArray(arr)) throw new Error();
      let added=0;
      arr.forEach(v=>{
        if(v.en && v.de && !vocab.some(x=>x.en.toLowerCase()===v.en.toLowerCase()&&x.de.toLowerCase()===v.de.toLowerCase())){
          vocab.push({id:newId(),en:String(v.en),de:String(v.de),pos:v.pos||"",ex:v.ex||null,box:Number(v.box)||0});
          added++;
        }
      });
      persist();counter();renderList();
      note(added+" neue Vokabeln importiert.");
    }catch(err){note("Datei konnte nicht gelesen werden.")}
  };
  reader.readAsText(file);
}

function renderList(){
  const c=$("list");c.textContent="";
  el("p","muted","Lokal in diesem Browser gespeichert.",c);
  const act=el("div","actions",null,c);
  if(vocab.length){
    const exp=el("button",null,"⬇ Export (JSON)",act);
    exp.onclick=exportVocab;
  }
  const impBtn=el("button",null,"⬆ Import (JSON)",act);
  const impFile=el("input",null,null,act);
  impFile.type="file";impFile.accept=".json";impFile.hidden=true;
  impFile.onchange=()=>{if(impFile.files[0])importVocab(impFile.files[0])};
  impBtn.onclick=()=>impFile.click();

  if(!vocab.length){el("p","muted","Noch keine Vokabeln. Übersetze ein Wort und tippe auf „In Vokabeln speichern“.",c);return}
  [...vocab].reverse().forEach(v=>{
    const r=el("div","row",null,c);const t=el("div","t",v.en+" — "+v.de,r);
    el("small",null,(v.pos?v.pos+" · ":"")+["neu","kennst du fast","gelernt","sicher"][v.box],t);
    spk(r,v.en,"en","🔊 EN");spk(r,v.de,"de","🔊 DE");const d=el("button",null,"✕",r);d.title="Löschen";
    d.onclick=()=>{vocab=vocab.filter(x=>x.id!==v.id);unstore(v);counter();renderList()};
  });
}

/* ---------- Training (Karteikarten mit Boxen 0–3) ---------- */
let cur=null,dir="en",shown=false;
function pick(){
  const w=[5,3,1.5,.5];
  const pool=vocab.length>1?vocab.filter(v=>!cur||v.id!==cur.id):vocab;
  let sum=pool.reduce((s,v)=>s+w[v.box],0),x=Math.random()*sum;
  for(const v of pool){x-=w[v.box];if(x<=0)return v}
  return pool[0];
}
function nextCard(){
  const c=$("train");c.textContent="";
  if(!vocab.length){el("p","muted","Speichere zuerst ein paar Vokabeln, dann kannst du hier üben.",c);return}
  cur=pick();dir=Math.random()<.5?"en":"de";shown=false;drawCard();
}
function drawCard(){
  const c=$("train");c.textContent="";
  const known=vocab.filter(v=>v.box>=3).length;
  el("div","muted",`Sicher gelernt: ${known} von ${vocab.length}`,c);
  const f=el("div","fc",null,c);
  const to=dir==="en"?"de":"en";
  el("div","lab",dir==="en"?"Englisch":"Deutsch",f);
  el("div","term",cur[dir],f);spk(f,cur[dir],dir,"🔊");
  if(!shown){
    const b=el("button","go","Antwort zeigen",f);b.onclick=()=>{shown=true;drawCard()};
  }else{
    el("div","ans",cur[to],f);spk(f,cur[to],to,"🔊");
    if(cur.ex)el("div","ex",cur.ex[dir],f);
    const two=el("div","two",null,f);
    const no=el("button",null,"Nochmal",two),yes=el("button","yes","Gewusst",two);
    no.onclick=()=>{cur.box=0;store(cur);nextCard()};
    yes.onclick=()=>{cur.box=Math.min(3,cur.box+1);store(cur);nextCard()};
  }
}
</script>
</body>
</html>
