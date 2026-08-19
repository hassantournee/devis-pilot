<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0f172a">
<title>Devis Pilot</title>
<style>
:root{--bg:#f5f7fb;--card:#fff;--text:#172033;--muted:#6b7280;--line:#e5e7eb;--blue:#2563eb;--green:#16a34a;--orange:#ea580c;--red:#dc2626;--purple:#7c3aed;--shadow:0 10px 28px rgba(15,23,42,.08)}
*{box-sizing:border-box}html,body{margin:0;min-height:100%;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;background:var(--bg);color:var(--text)}button,input,select,textarea{font:inherit}
.app{max-width:960px;margin:auto;padding:16px 14px 100px}.top{display:flex;justify-content:space-between;align-items:center;gap:12px}.brand{display:flex;gap:10px;align-items:center}.logo{width:46px;height:46px;border-radius:15px;background:linear-gradient(145deg,#2563eb,#7c3aed);color:#fff;display:grid;place-items:center;font-weight:900}h1{margin:0;font-size:27px}.sub{font-size:12px;color:var(--muted)}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-top:17px}.stat{background:var(--card);border-radius:18px;padding:14px;box-shadow:var(--shadow)}.stat .l{font-size:12px;color:var(--muted);font-weight:700}.stat .v{font-size:27px;font-weight:950;margin-top:6px}.stat.due .v{color:var(--orange)}
.toolbar{display:grid;grid-template-columns:1fr auto;gap:9px;margin-top:16px}.search{background:#fff;border:1px solid var(--line);border-radius:15px;padding:0 12px;box-shadow:var(--shadow)}.search input{width:100%;border:0;outline:0;padding:14px;background:transparent}.add{border:0;border-radius:15px;background:var(--blue);color:#fff;font-weight:900;padding:0 17px}
.filters{display:flex;gap:7px;overflow-x:auto;margin-top:10px}.filter{border:1px solid var(--line);background:#fff;border-radius:999px;padding:9px 12px;font-size:13px;font-weight:800;color:var(--muted);white-space:nowrap}.filter.active{background:#172033;color:#fff}
.head{display:flex;justify-content:space-between;align-items:center;margin:19px 2px 9px}.title{font-weight:950;font-size:18px}.link{border:0;background:transparent;color:var(--blue);font-weight:800}.list{display:grid;gap:10px}.quote{background:#fff;border-radius:18px;padding:14px;box-shadow:var(--shadow);border-left:6px solid #cbd5e1}.quote.accepted{border-left-color:var(--green)}.quote.refused{border-left-color:var(--red)}.quote.due{border-left-color:var(--orange)}.qtop{display:flex;justify-content:space-between;gap:10px}.client{font-size:20px;font-weight:950}.project{font-size:13px;color:var(--muted)}.number{font-size:11px;color:var(--muted);font-weight:800}.amount{font-size:23px;font-weight:950}.badges{display:flex;gap:6px;flex-wrap:wrap;margin-top:9px}.badge{font-size:11px;font-weight:900;padding:5px 8px;border-radius:999px;background:#f1f5f9}.badge.due{background:#ffedd5;color:#c2410c}.badge.sent{background:#dbeafe;color:#1d4ed8}.badge.accepted{background:#dcfce7;color:#15803d}.badge.refused{background:#fee2e2;color:#b91c1c}.badge.draft{background:#ede9fe;color:#6d28d9}
.meta{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;margin-top:10px}.m{background:#f8fafc;border-radius:11px;padding:8px}.m .l{font-size:9px;color:var(--muted);font-weight:800}.m .v{font-size:12px;font-weight:850;margin-top:2px}.actions{display:flex;gap:7px;flex-wrap:wrap;margin-top:10px}.btn{border:1px solid var(--line);background:#fff;border-radius:11px;padding:8px 10px;font-size:12px;font-weight:850}.btn.primary{background:var(--blue);color:#fff;border-color:var(--blue)}.btn.ok{background:#dcfce7;color:#15803d}.btn.no{background:#fee2e2;color:#b91c1c}
.empty{background:#fff;border-radius:18px;padding:30px;text-align:center;color:var(--muted);box-shadow:var(--shadow)}.fab{position:fixed;right:18px;bottom:22px;width:62px;height:62px;border:0;border-radius:21px;background:linear-gradient(145deg,#2563eb,#7c3aed);color:#fff;font-size:34px;box-shadow:0 14px 34px rgba(37,99,235,.3)}
.modal{position:fixed;inset:0;background:rgba(15,23,42,.42);display:none;align-items:flex-end;z-index:50}.modal.open{display:flex}.sheet{width:100%;max-width:760px;margin:auto;background:#fff;border-radius:25px 25px 0 0;padding:18px 16px 24px;max-height:92vh;overflow:auto}.sheet h2{margin:0 0 14px}.field{margin:10px 0}.field label{display:block;font-size:12px;font-weight:900;margin-bottom:5px;color:#475569}.field input,.field select,.field textarea{width:100%;border:1px solid #dbe1ea;border-radius:13px;padding:12px;outline:none}.field textarea{min-height:82px}.row{display:grid;grid-template-columns:1fr 1fr;gap:8px}.wide{width:100%;border:0;border-radius:14px;padding:13px;font-weight:950;margin-top:8px}.wide.primary{background:var(--blue);color:#fff}.wide.secondary{background:#eef2f7}.wide.danger{background:#fee2e2;color:#b91c1c}.template{background:#f8fafc;border:1px solid var(--line);border-radius:14px;padding:12px;margin-top:10px}.template .t{font-size:13px;font-weight:950}.template .body{white-space:pre-wrap;font-size:13px;line-height:1.45;margin-top:6px}
.toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%) translateY(18px);background:#111827;color:#fff;padding:10px 14px;border-radius:999px;opacity:0;transition:.2s;z-index:80}.toast.show{opacity:1;transform:translateX(-50%)}
@media(max-width:700px){.stats{grid-template-columns:repeat(2,1fr)}.meta{grid-template-columns:1fr 1fr}}@media(max-width:470px){.qtop{display:block}.amount{margin-top:6px}.row{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="app">
<div class="top"><div class="brand"><div class="logo">DP</div><div><h1>Devis Pilot</h1><div class="sub">Suivi & relances pour artisans</div></div></div><button id="settingsBtn" class="btn">⚙ Réglages</button></div>

<div class="stats">
<div class="stat due"><div class="l">À relancer aujourd'hui</div><div id="sDue" class="v">0</div></div>
<div class="stat"><div class="l">Devis en cours</div><div id="sOpen" class="v">0</div></div>
<div class="stat"><div class="l">Montant en attente</div><div id="sPending" class="v">0 €</div></div>
<div class="stat"><div class="l">Accepté ce mois</div><div id="sWon" class="v">0 €</div></div>
</div>

<div class="toolbar"><div class="search"><input id="search" placeholder="Client, chantier, n° devis…"></div><button id="addQuote" class="add">+ Nouveau devis</button></div>
<div class="filters">
<button class="filter active" data-f="all">Tous</button><button class="filter" data-f="due">À relancer</button><button class="filter" data-f="draft">À envoyer</button><button class="filter" data-f="sent">Envoyés</button><button class="filter" data-f="accepted">Acceptés</button><button class="filter" data-f="refused">Refusés</button>
</div>
<div class="head"><div id="listTitle" class="title">Tous les devis</div><button id="sortBtn" class="link">Plus récents</button></div>
<div id="list" class="list"></div>
</div>

<button id="fab" class="fab">+</button>

<div id="quoteModal" class="modal"><div class="sheet">
<h2 id="modalTitle">Nouveau devis</h2><input id="editId" type="hidden">
<div class="row"><div class="field"><label>N° devis</label><input id="number"></div><div class="field"><label>Montant TTC (€)</label><input id="amount" type="number" step="0.01"></div></div>
<div class="field"><label>Client</label><input id="client"></div><div class="field"><label>Chantier / objet</label><input id="project"></div>
<div class="row"><div class="field"><label>Téléphone</label><input id="phone"></div><div class="field"><label>Email</label><input id="email"></div></div>
<div class="row"><div class="field"><label>Date devis</label><input id="quoteDate" type="date"></div><div class="field"><label>Statut</label><select id="status"><option value="draft">À envoyer</option><option value="sent">Envoyé</option><option value="accepted">Accepté</option><option value="refused">Refusé</option></select></div></div>
<div class="row"><div class="field"><label>Date d'envoi</label><input id="sentDate" type="date"></div><div class="field"><label>Prochaine relance</label><input id="nextFollowup" type="date"></div></div>
<div class="field"><label>Notes</label><textarea id="notes"></textarea></div>
<button id="saveQuote" class="wide primary">Enregistrer</button><button class="wide secondary close">Annuler</button><button id="deleteQuote" class="wide danger" style="display:none">Supprimer ce devis</button>
</div></div>

<div id="followModal" class="modal"><div class="sheet"><h2>Relancer le client</h2><div id="followInfo" class="template"></div><div id="messages"></div><button class="wide secondary close">Fermer</button></div></div>

<div id="settingsModal" class="modal"><div class="sheet"><h2>Réglages</h2>
<div class="row"><div class="field"><label>Relance 1 (jours)</label><input id="d1" type="number" value="3"></div><div class="field"><label>Relance 2 (jours)</label><input id="d2" type="number" value="7"></div></div>
<div class="field"><label>Relance 3 (jours)</label><input id="d3" type="number" value="14"></div><div class="field"><label>Entreprise</label><input id="business"></div><div class="field"><label>Signature</label><input id="signature"></div>
<button id="saveSettings" class="wide primary">Enregistrer</button><button class="wide secondary close">Annuler</button></div></div>
<div id="toast" class="toast"></div>

<script>
const DEFAULT={settings:{d1:3,d2:7,d3:14,business:"",signature:""},quotes:[]};
let state=JSON.parse(localStorage.getItem("devisPilotV1")||"null")||DEFAULT, filter="all", newest=true;
const $=id=>document.getElementById(id), today=()=>new Date().toISOString().slice(0,10), money=v=>new Intl.NumberFormat("fr-FR",{style:"currency",currency:"EUR"}).format(Number(v||0));
const date=s=>s?new Date(s+"T12:00:00"):null, fmt=s=>s?date(s).toLocaleDateString("fr-FR"):"—";
function addDays(s,n){const d=date(s);if(!d)return "";d.setDate(d.getDate()+Number(n));return d.toISOString().slice(0,10)}
function closed(q){return q.status==="accepted"||q.status==="refused"} function due(q){return !closed(q)&&q.nextFollowup&&q.nextFollowup<=today()}
function label(s){return {draft:"À envoyer",sent:"Envoyé",accepted:"Accepté",refused:"Refusé"}[s]||s}
function save(){localStorage.setItem("devisPilotV1",JSON.stringify(state));render()}
function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2,6)}
function nextNumber(){const y=new Date().getFullYear(),nums=state.quotes.map(q=>q.number||"").filter(n=>n.startsWith(y+"-")).map(n=>Number(n.split("-")[1])||0);return y+"-"+String((nums.length?Math.max(...nums):0)+1).padStart(3,"0")}
function esc(v){return String(v??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c])}
function open(id){$(id).classList.add("open")} function close(){document.querySelectorAll(".modal").forEach(m=>m.classList.remove("open"))}
document.querySelectorAll(".close").forEach(b=>b.onclick=close);document.querySelectorAll(".modal").forEach(m=>m.onclick=e=>{if(e.target===m)close()});
function renderStats(){const openQ=state.quotes.filter(q=>!closed(q));$("sDue").textContent=openQ.filter(due).length;$("sOpen").textContent=openQ.length;$("sPending").textContent=money(openQ.reduce((s,q)=>s+Number(q.amount||0),0));$("sWon").textContent=money(state.quotes.filter(q=>q.status==="accepted"&&(q.acceptedDate||"").slice(0,7)===today().slice(0,7)).reduce((s,q)=>s+Number(q.amount||0),0))}
function filtered(){let a=state.quotes.filter(q=>(q.number+" "+q.client+" "+q.project+" "+q.notes).toLowerCase().includes($("search").value.toLowerCase()));if(filter==="due")a=a.filter(due);else if(filter!=="all")a=a.filter(q=>q.status===filter);return [...a].sort((a,b)=>newest?(b.quoteDate||"").localeCompare(a.quoteDate||""):(a.quoteDate||"").localeCompare(b.quoteDate||""))}
function renderList(){const a=filtered(),titles={all:"Tous les devis",due:"À relancer",draft:"À envoyer",sent:"Envoyés",accepted:"Acceptés",refused:"Refusés"};$("listTitle").textContent=titles[filter];if(!a.length){$("list").innerHTML='<div class="empty">Aucun devis dans cette vue.</div>';return}$("list").innerHTML=a.map(q=>`<div class="quote ${q.status} ${due(q)?"due":""}"><div class="qtop"><div><div class="number">DEVIS #${esc(q.number||"—")}</div><div class="client">${esc(q.client)}</div><div class="project">${esc(q.project||"Sans objet")}</div></div><div class="amount">${money(q.amount)}</div></div><div class="badges"><span class="badge ${q.status}">${label(q.status)}</span>${due(q)?'<span class="badge due">Relance aujourd’hui</span>':""}${q.followupCount?`<span class="badge">${q.followupCount} relance(s)</span>`:""}</div><div class="meta"><div class="m"><div class="l">DATE DEVIS</div><div class="v">${fmt(q.quoteDate)}</div></div><div class="m"><div class="l">ENVOYÉ LE</div><div class="v">${fmt(q.sentDate)}</div></div><div class="m"><div class="l">PROCHAINE RELANCE</div><div class="v">${closed(q)?"—":fmt(q.nextFollowup)}</div></div></div><div class="actions">${!closed(q)?`<button class="btn primary" onclick="follow('${q.id}')">Relancer</button><button class="btn ok" onclick="setStatus('${q.id}','accepted')">Accepté</button><button class="btn no" onclick="setStatus('${q.id}','refused')">Refusé</button>`:""}<button class="btn" onclick="edit('${q.id}')">Modifier</button></div></div>`).join("")}
function render(){renderStats();renderList()}
function reset(){modalTitle.textContent="Nouveau devis";editId.value="";number.value=nextNumber();amount.value="";client.value="";project.value="";phone.value="";email.value="";quoteDate.value=today();status.value="draft";sentDate.value="";nextFollowup.value="";notes.value="";deleteQuote.style.display="none"}
function newQuote(){reset();open("quoteModal")} addQuote.onclick=fab.onclick=newQuote;
status.onchange=()=>{if(status.value==="sent"&&!sentDate.value){sentDate.value=today();nextFollowup.value=addDays(today(),state.settings.d1)}}
saveQuote.onclick=()=>{if(!client.value.trim())return alert("Ajoute le nom du client.");const id=editId.value||uid(),old=state.quotes.find(q=>q.id===id)||{},q={...old,id,number:number.value.trim(),amount:Number(amount.value||0),client:client.value.trim(),project:project.value.trim(),phone:phone.value.trim(),email:email.value.trim(),quoteDate:quoteDate.value||today(),status:status.value,sentDate:sentDate.value,nextFollowup:nextFollowup.value,notes:notes.value.trim(),followupCount:old.followupCount||0};if(q.status==="accepted"&&!q.acceptedDate)q.acceptedDate=today();if(closed(q))q.nextFollowup="";const i=state.quotes.findIndex(x=>x.id===id);i>=0?state.quotes[i]=q:state.quotes.push(q);close();save();toastMsg("Devis enregistré")};
window.edit=id=>{const q=state.quotes.find(x=>x.id===id);if(!q)return;modalTitle.textContent="Modifier le devis";editId.value=q.id;number.value=q.number||"";amount.value=q.amount||"";client.value=q.client||"";project.value=q.project||"";phone.value=q.phone||"";email.value=q.email||"";quoteDate.value=q.quoteDate||"";status.value=q.status||"draft";sentDate.value=q.sentDate||"";nextFollowup.value=q.nextFollowup||"";notes.value=q.notes||"";deleteQuote.style.display="block";open("quoteModal")};
deleteQuote.onclick=()=>{if(confirm("Supprimer définitivement ce devis ?")){state.quotes=state.quotes.filter(q=>q.id!==editId.value);close();save()}};
window.setStatus=(id,s)=>{const q=state.quotes.find(x=>x.id===id);q.status=s;q.nextFollowup="";if(s==="accepted")q.acceptedDate=today();save()};
function msg(q,l){const sig=state.settings.signature||state.settings.business||"";if(l===1)return `Bonjour ${q.client},\n\nJe me permets de revenir vers vous concernant le devis ${q.number||""} pour ${q.project||"votre projet"}. Avez-vous eu le temps d'en prendre connaissance ? Je reste disponible si vous avez la moindre question.\n\nBien cordialement,\n${sig}`;if(l===2)return `Bonjour ${q.client},\n\nJe reviens vers vous au sujet du devis ${q.number||""}. Votre projet est-il toujours d'actualité ? Je reste disponible si vous souhaitez échanger sur certains points.\n\nBien cordialement,\n${sig}`;return `Bonjour ${q.client},\n\nDernier petit message concernant le devis ${q.number||""}. Sans retour de votre part, je considérerai le projet comme reporté pour le moment. Je reste bien entendu disponible si vous souhaitez le reprendre.\n\nBien cordialement,\n${sig}`}
window.follow=id=>{const q=state.quotes.find(x=>x.id===id),l=Math.min(3,(q.followupCount||0)+1),m=msg(q,l);followInfo.innerHTML=`<div class="t">${esc(q.client)} — ${money(q.amount)}</div><div class="body">Relance n°${l} · devis ${esc(q.number||"")}</div>`;messages.innerHTML=`<div class="template"><div class="t">Message conseillé</div><div class="body">${esc(m)}</div><button class="btn primary" onclick='copyText(${JSON.stringify(m)})'>Copier le message</button></div><button class="wide primary" onclick="markFollow('${q.id}',${l})">J'ai effectué la relance</button>`;open("followModal")};
window.copyText=async t=>{try{await navigator.clipboard.writeText(t);toastMsg("Message copié")}catch{prompt("Copie le message :",t)}}
window.markFollow=(id,l)=>{const q=state.quotes.find(x=>x.id===id);q.followupCount=(q.followupCount||0)+1;q.lastFollowup=today();q.nextFollowup=l===1?addDays(q.sentDate||q.quoteDate,state.settings.d2):l===2?addDays(q.sentDate||q.quoteDate,state.settings.d3):addDays(today(),7);close();save();toastMsg("Relance enregistrée")};
document.querySelectorAll(".filter").forEach(b=>b.onclick=()=>{document.querySelectorAll(".filter").forEach(x=>x.classList.remove("active"));b.classList.add("active");filter=b.dataset.f;renderList()});search.oninput=renderList;sortBtn.onclick=()=>{newest=!newest;sortBtn.textContent=newest?"Plus récents":"Plus anciens";renderList()};
settingsBtn.onclick=()=>{d1.value=state.settings.d1;d2.value=state.settings.d2;d3.value=state.settings.d3;business.value=state.settings.business||"";signature.value=state.settings.signature||"";open("settingsModal")};saveSettings.onclick=()=>{state.settings={d1:Number(d1.value||3),d2:Number(d2.value||7),d3:Number(d3.value||14),business:business.value.trim(),signature:signature.value.trim()};close();save()};
function toastMsg(m){toast.textContent=m;toast.classList.add("show");clearTimeout(toastMsg.t);toastMsg.t=setTimeout(()=>toast.classList.remove("show"),1500)}
render();
</script>
</body>
</html>
