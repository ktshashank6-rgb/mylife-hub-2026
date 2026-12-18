# mylife-hub-2026
My personal app
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#d8edff">
<link rel="manifest" href="manifest.json">
<title>MyLife Hub</title>
<style>
:root{--blue:#287fc2;--ink:#174c7e;--pale:#eaf5ff;--line:#d5e9f8;--white:#fff}
*{box-sizing:border-box}body{margin:0;background:var(--pale);color:var(--ink);font:16px Arial,sans-serif}
header{background:#d5ebff;padding:20px 16px;text-align:center;border-bottom:1px solid var(--line)}
header h1{margin:0;font-size:27px}header p{margin:7px 0 0;color:#52799b}
main{max-width:1050px;margin:auto;padding:16px}
nav{display:flex;gap:8px;overflow:auto;padding:4px 0 14px}
nav button,.btn{border:0;border-radius:10px;padding:10px 13px;background:#fff;color:var(--ink);font-weight:700;white-space:nowrap;cursor:pointer}
nav button.active,.btn.primary{background:var(--blue);color:#fff}
.panel{background:#fff;border:1px solid var(--line);border-radius:16px;padding:16px;margin-bottom:14px;box-shadow:0 3px 12px #174c7e0b}
h2{font-size:21px;margin:0 0 14px}h3{font-size:17px;margin:0 0 10px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:10px}
.tile{padding:17px;background:#f2f8ff;border:1px solid var(--line);border-radius:13px;text-align:left;color:var(--ink);font-weight:700;cursor:pointer}
.tile span{display:block;font-size:25px;margin-bottom:8px}
label{display:block;font-size:13px;font-weight:700;margin:10px 0 5px}
input,textarea,select{width:100%;padding:11px;border:1px solid #c9dfef;border-radius:9px;font:inherit;background:#fff;color:#173f60}
textarea{min-height:90px;resize:vertical}
form .btn{margin-top:12px}
.item{padding:11px 0;border-bottom:1px solid #e7f0f7;display:flex;gap:10px;align-items:flex-start;justify-content:space-between}
.item:last-child{border:0}.item small{display:block;color:#6686a3;margin-top:4px;white-space:pre-wrap}
.item button{border:0;background:#eef6fd;color:#245b88;border-radius:8px;padding:7px 9px;cursor:pointer}
.muted{color:#6686a3;font-size:13px}.stat{font-size:24px;font-weight:700;margin-top:5px}
.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.notice{background:#fff8df;border:1px solid #f2dfa2;color:#705719;border-radius:10px;padding:11px;font-size:13px;line-height:1.45}
.hidden{display:none!important}
@media(min-width:700px){main{padding:24px}header{padding:26px}}
</style>
</head>
<body>
<header><h1>💙 MyLife Hub</h1><p>Manage your day. Build your future.</p></header>
<main>
<nav id="nav"></nav>
<section id="app"></section>
<p class="muted">Your information is saved in this browser on this device. Export a backup regularly.</p>
</main>
<script>
const sections=[
 ["home","🏠","Home"],["planner","📅","Planner"],["notes","📝","Notes"],["expenses","💰","Expenses"],
 ["study","📚","Study"],["diary","📖","Diary"],["todo","✅","To-do"],["business","💼","Business"]
];
const $=s=>document.querySelector(s);
let current="home";
function load(k){try{return JSON.parse(localStorage.getItem("mh_"+k)||"[]")}catch{return []}}
function save(k,v){localStorage.setItem("mh_"+k,JSON.stringify(v))}
function esc(s){return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function go(id){current=id;render()}
function shell(title,body){return `<div class="panel"><h2>${title}</h2>${body}</div>`}
function form(fields,button="Save"){return `<form id="entryForm">${fields}<button class="btn primary">${button}</button></form>`}
function field(label,name,type="text",placeholder=""){return `<label>${label}</label><input name="${name}" type="${type}" placeholder="${placeholder}" ${type==="date"?"":""}>`}
function area(label,name,placeholder=""){return `<label>${label}</label><textarea name="${name}" placeholder="${placeholder}"></textarea>`}
function listHTML(items,kind){if(!items.length)return `<p class="muted">Nothing saved yet. Add your first entry above.</p>`;return items.slice().reverse().map((x,i)=>`<div class="item"><div>${kind==="todo"?`<input aria-label="Complete task" type="checkbox" style="width:auto" ${x.done?"checked":""} onchange="toggleTodo('${x.id}')"> `:""}<strong>${esc(x.title||x.subject||x.name||x.text||"Entry")}</strong><small>${esc(x.date||x.category||x.time||"")}${x.amount!==undefined?" · ₹"+esc(x.amount):""}${x.body?"\n"+esc(x.body):""}${x.note?"\n"+esc(x.note):""}</small></div><button onclick="removeItem('${kind}','${x.id}')">Delete</button></div>`).join("")}
function render(){
 $("#nav").innerHTML=sections.map(([id,icon,label])=>`<button class="${id===current?"active":""}" onclick="go('${id}')">${icon} ${label}</button>`).join("");
 let out="";
 if(current==="home"){
  out=`<div class="panel"><h2>Welcome to your dashboard</h2><p class="muted">Your personal space, all in one place.</p><div class="grid">${sections.slice(1).map(([id,ic,n])=>`<button class="tile" onclick="go('${id}')"><span>${ic}</span>${n}</button>`).join("")}</div></div>
  <div class="two">${shell("Quick overview",`<div class="stat">${load("todo").filter(x=>!x.done).length}</div><p class="muted">Tasks still to do</p>`)}${shell("Expense total",`<div class="stat">₹${load("expenses").reduce((a,x)=>a+Number(x.amount||0),0).toFixed(2)}</div><p class="muted">Recorded expenses</p>`)}</div>`;
 } else if(current==="planner"){
  out=shell("📅 Daily Planner",form(field("Date","date","date")+field("Plan title","title")+area("Details","body","What do you want to do today?"))+listHTML(load("planner"),"planner"));
 } else if(current==="notes"){
  out=shell("📝 My Notes",form(field("Note title","title")+area("Your note","body","Write your note here..."))+listHTML(load("notes"),"notes"));
 } else if(current==="expenses"){
  out=shell("💰 Expense Tracker",form(field("Description","title")+field("Amount (₹)","amount","number")+`<label>Type</label><select name="category"><option>Expense</option><option>Income</option></select>`+field("Date","date","date"))+`<div class="stat">Net recorded: ₹${(load("expenses").reduce((a,x)=>a+(x.category==="Income"?1:-1)*Number(x.amount||0),0)).toFixed(2)}</div>`+listHTML(load("expenses"),"expenses"));
 } else if(current==="study"){
  out=shell("📚 Study Timetable",form(field("Subject","subject")+field("Date","date","date")+field("Study time","time")+area("Topic / task","body","What will you study?"))+listHTML(load("study"),"study"));
 } else if(current==="diary"){
  out=shell("📖 Personal Diary",`<div class="notice">Privacy reminder: this starter version stores diary entries in this browser without a password. Avoid saving highly sensitive information.</div>`+form(field("Date","date","date")+field("Entry title","title")+area("Your diary entry","body","Write about your day..."))+listHTML(load("diary"),"diary"));
 } else if(current==="todo"){
  out=shell("✅ To-do List",form(field("Task","title")+field("Due date","date","date"))+listHTML(load("todo"),"todo"));
 } else if(current==="business"){
  out=shell("💼 Business Manager",form(field("Item / sale name","title")+field("Amount (₹)","amount","number")+`<label>Record type</label><select name="category"><option>Sale</option><option>Cost</option></select>`+field("Date","date","date")+area("Details","body","Optional details"))+`<div class="stat">Sales: ₹${load("business").filter(x=>x.category==="Sale").reduce((a,x)=>a+Number(x.amount||0),0).toFixed(2)} · Costs: ₹${load("business").filter(x=>x.category==="Cost").reduce((a,x)=>a+Number(x.amount||0),0).toFixed(2)}</div>`+listHTML(load("business"),"business"));
 }
 out+=`<div class="panel"><h3>Backup your data</h3><p class="muted">Download a copy of your saved entries as a JSON backup.</p><button class="btn" onclick="backup()">Export backup</button> <button class="btn" onclick="document.getElementById('restoreFile').click()">Restore backup</button><input id="restoreFile" type="file" accept="application/json" class="hidden" onchange="restore(event)"></div>`;
 $("#app").innerHTML=out;
 const f=$("#entryForm");if(f)f.addEventListener("submit",e=>{e.preventDefault();const d=Object.fromEntries(new FormData(f).entries());const arr=load(current);arr.push({...d,id:Date.now().toString(),done:false});save(current,arr);render()});
}
function removeItem(k,id){save(k,load(k).filter(x=>x.id!==id));render()}
function toggleTodo(id){let a=load("todo");a=a.map(x=>x.id===id?{...x,done:!x.done}:x);save("todo",a);render()}
function backup(){let data={};sections.slice(1).forEach(([id])=>data[id]=load(id));let blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});let a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="mylife-hub-backup.json";a.click();URL.revokeObjectURL(a.href)}
function restore(e){let file=e.target.files[0];if(!file)return;let r=new FileReader();r.onload=()=>{try{let d=JSON.parse(r.result);sections.slice(1).forEach(([id])=>{if(Array.isArray(d[id]))save(id,d[id])});render();alert("Backup restored.")}catch{alert("That backup file could not be read.")}};r.readAsText(file)}
if("serviceWorker" in navigator && location.protocol.startsWith("http"))navigator.serviceWorker.register("./sw.js").catch(()=>{});
render();
</script>
</body></html>
const CACHE="mylife-hub-v1";
const FILES=["./","./index.html","./manifest.json"];
self.addEventListener("install",e=>e.waitUntil(caches.open(CACHE).then(c=>c.addAll(FILES))));
self.addEventListener("activate",e=>e.waitUntil(caches.keys().then(keys=>Promise.all(keys.filter(k=>k!==CACHE).map(k=>caches.delete(k))))));
self.addEventListener("fetch",e=>{if(e.request.method!=="GET")return;e.respondWith(caches.match(e.request).then(cached=>cached||fetch(e.request).then(r=>{let copy=r.clone();caches.open(CACHE).then(c=>c.put(e.request,copy));return r}).catch(()=>caches.match("./index.html"))))});
