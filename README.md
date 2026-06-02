<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Watch Tracker Pro</title>
<style>
body{margin:0;background:#0b0b0f;color:#fff;font-family:-apple-system,sans-serif}
header{padding:16px;font-size:24px;font-weight:700}
.wrap{padding:12px 12px 90px}
.tabs{display:flex;gap:6px;overflow:auto;margin-bottom:12px}
.tab{background:#222;border:none;color:#fff;padding:10px;border-radius:10px}
.active{background:#4f46e5}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.card{background:#1a1a22;border-radius:12px;overflow:hidden}
.poster{width:100%;aspect-ratio:2/3;object-fit:cover;background:#333}
.info{padding:10px}
button{border:none;border-radius:8px;padding:8px;color:#fff;background:#4f46e5;margin-top:6px;width:100%}
.secondary{background:#444}
.fab{position:fixed;right:20px;bottom:20px;width:60px;height:60px;border-radius:50%;font-size:28px}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.8);align-items:center;justify-content:center}
.box{background:#1a1a22;width:90%;max-width:500px;padding:16px;border-radius:12px}
input{width:100%;padding:12px;border:none;border-radius:10px;background:#222;color:#fff;box-sizing:border-box}
.result{display:flex;gap:10px;padding:8px;border-bottom:1px solid #333;cursor:pointer}
.result img{width:50px;height:75px;object-fit:cover}
</style>
</head>
<body>
<header>🎬 Watch Tracker Pro</header>
<div class="wrap">
<div class="tabs">
<button class="tab active" onclick="setTab('watchlist',this)">📌 Watchlist</button>
<button class="tab" onclick="setTab('watching',this)">▶ Watching</button>
<button class="tab" onclick="setTab('movies',this)">🎬 Movies</button>
<button class="tab" onclick="setTab('history',this)">📚 History</button>
<button class="tab" onclick="setTab('favorites',this)">❤️ Favorites</button>
<button class="tab" onclick="setTab('stats',this)">📊 Stats</button>
</div>
<div id="content"></div>
</div>

<button class="fab" onclick="openModal()">+</button>

<div id="modal" class="modal">
<div class="box">
<input id="search" placeholder="Search TMDb via your Worker">
<div id="results"></div>
<button class="secondary" onclick="closeModal()">Close</button>
</div>
</div>

<script>
const WORKER_URL="https://watch-tracker.jonnieboggs756.workers.dev";
let tab="watchlist";
let items=JSON.parse(localStorage.getItem("wtpro_v2")||"[]");

function save(){localStorage.setItem("wtpro_v2",JSON.stringify(items));}
function openModal(){modal.style.display="flex";}
function closeModal(){modal.style.display="none";results.innerHTML="";search.value="";}

search.oninput=async()=>{
 const q=search.value.trim();
 if(q.length<2) return results.innerHTML="";
 const r=await fetch(WORKER_URL+"?q="+encodeURIComponent(q));
 const d=await r.json();
 results.innerHTML=(d.results||[]).slice(0,10).map(x=>{
   const t=x.title||x.name||"Unknown";
   const y=(x.release_date||x.first_air_date||"").slice(0,4);
   const p=x.poster_path?`https://image.tmdb.org/t/p/w200${x.poster_path}`:"";
   return `<div class="result" onclick='addMedia(${JSON.stringify(JSON.stringify(x))})'>
   ${p?`<img src="${p}">`:""}
   <div>${t}<br><small>${y}</small></div></div>`;
 }).join("");
};

function addMedia(raw){
 const x=JSON.parse(raw);
 const title=x.title||x.name;
 if(items.some(i=>i.title.toLowerCase()===title.toLowerCase())) return alert("Already added");
 items.push({
   id:Date.now(),
   title,
   year:(x.release_date||x.first_air_date||"").slice(0,4),
   poster:x.poster_path||"",
   type:x.media_type==="tv"?"show":"movie",
   status:"watchlist",
   season:1,
   episode:1,
   rating:0,
   favorite:false,
   watchedCount:0,
   lastUpdated:Date.now()
 });
 save(); render(); closeModal();
}

function setTab(t,b){tab=t;document.querySelectorAll(".tab").forEach(x=>x.classList.remove("active"));b.classList.add("active");render();}
function start(id){let i=find(id);i.status=i.type==="movie"?"completed":"watching";i.watchedCount++;touch(i);}
function nextEp(id){let i=find(id);i.episode++;touch(i);}
function complete(id){let i=find(id);i.status="completed";touch(i);}
function fav(id){let i=find(id);i.favorite=!i.favorite;touch(i);}
function rate(id){let v=prompt("Rating 1-10"); if(!v)return; let i=find(id); i.rating=Number(v)||0; touch(i);}
function rewatch(id){let i=find(id);i.watchedCount++;i.status=i.type==="show"?"watching":"completed";i.season=1;i.episode=1;touch(i);}
function del(id){items=items.filter(x=>x.id!==id);save();render();}
function find(id){return items.find(x=>x.id===id);}
function touch(i){i.lastUpdated=Date.now();save();render();}

function card(i){
 const p=i.poster?`https://image.tmdb.org/t/p/w300${i.poster}`:"";
 return `<div class="card">
 ${p?`<img class="poster" src="${p}">`:`<div class="poster"></div>`}
 <div class="info">
 <b>${i.title}</b><br>
 <small>${i.year}</small><br>
 <small>⭐ ${i.rating||"-"} | Watched ${i.watchedCount}x</small><br>
 ${i.type==="show"?`<small>S${i.season} E${i.episode}</small><br>`:""}
 <button onclick="fav(${i.id})">${i.favorite?"❤️ Remove Favorite":"❤️ Favorite"}</button>
 <button onclick="rate(${i.id})">⭐ Rate</button>
 ${tab==="watchlist"?`<button onclick="start(${i.id})">Start Watching</button>`:""}
 ${tab==="watching"?`<button onclick="nextEp(${i.id})">Next Episode</button><button class="secondary" onclick="complete(${i.id})">Complete</button>`:""}
 ${tab==="history"?`<button onclick="rewatch(${i.id})">Rewatch</button>`:""}
 <button class="secondary" onclick="del(${i.id})">Delete</button>
 </div></div>`;
}

function render(){
 if(tab==="stats"){
  const movies=items.filter(x=>x.type==="movie").length;
  const favs=items.filter(x=>x.favorite).length;
  const completed=items.filter(x=>x.status==="completed").length;
  content.innerHTML=`<h2>Stats</h2><p>Movies: ${movies}</p><p>Completed: ${completed}</p><p>Favorites: ${favs}</p>`;
  return;
 }
 let list=items.filter(x=>
  tab==="watchlist"?x.status==="watchlist":
  tab==="watching"?x.status==="watching":
  tab==="movies"?x.type==="movie":
  tab==="history"?x.status==="completed":
  x.favorite
 );
 list.sort((a,b)=>b.lastUpdated-a.lastUpdated);
 content.innerHTML=`<div class="grid">${list.map(card).join("")}</div>`;
}
render();
</script>
</body>
</html>
