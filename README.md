# watch-tracker

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Watch Tracker</title>
<style>
body{margin:0;font-family:-apple-system,BlinkMacSystemFont,sans-serif;background:#0b0b0f;color:#fff}
header{padding:18px;font-size:24px;font-weight:700}
.container{padding:0 18px 90px}
.search,input,select{width:100%;box-sizing:border-box;padding:12px;border:none;border-radius:12px;background:#1b1b24;color:#fff}
.search{margin-bottom:14px}
.tabs{display:flex;gap:8px;margin-bottom:14px}
.tab,button{border:none;border-radius:10px;padding:10px;color:#fff;background:#333}
.tab.active,.primary{background:#4f46e5}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.card{background:#1a1a22;padding:12px;border-radius:14px}
.title{font-weight:700}
.meta{font-size:12px;opacity:.75;margin-top:6px}
button{width:100%;margin-top:8px}
.danger{background:#8b1e1e}
.fab{position:fixed;right:20px;bottom:20px;width:60px;height:60px;border-radius:50%;font-size:28px;background:#4f46e5}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.8);display:none;align-items:center;justify-content:center}
.modal-content{width:90%;max-width:420px;background:#1a1a22;padding:20px;border-radius:14px}
.empty{text-align:center;opacity:.6;padding:30px}
h3{margin-top:0}
</style>
</head>
<body>

<header>🎬 Watch Tracker</header>

<div class="container">
<input id="search" class="search" placeholder="Search..." oninput="render()">

<div class="tabs">
<button class="tab active" onclick="switchTab('watching',this)">Watching</button>
<button class="tab" onclick="switchTab('movies',this)">Movies</button>
<button class="tab" onclick="switchTab('history',this)">History</button>
</div>

<div id="content"></div>
</div>

<button class="fab" onclick="openModal()">+</button>

<div class="modal" id="modal">
<div class="modal-content">
<h3>Add Item</h3>

<select id="type">
<option value="show">TV Show</option>
<option value="movie">Movie</option>
</select>

<br><br>
<input id="title" placeholder="Title">
<br><br>
<input id="season" type="number" placeholder="Season (TV only)">
<br><br>
<input id="episode" type="number" placeholder="Episode (TV only)">

<button class="primary" onclick="addItem()">Save</button>
<button onclick="closeModal()">Cancel</button>
</div>
</div>

<script>
let currentTab="watching";
let library=JSON.parse(localStorage.getItem("watch-library")||"[]");

function save(){
 localStorage.setItem("watch-library",JSON.stringify(library));
}

function openModal(){document.getElementById("modal").style.display="flex";}
function closeModal(){document.getElementById("modal").style.display="none";}

document.getElementById("modal").addEventListener("click",e=>{
 if(e.target.id==="modal") closeModal();
});

function addItem(){
 const title=document.getElementById("title").value.trim();
 if(!title) return;

 const exists=library.some(x=>x.title.toLowerCase()===title.toLowerCase());
 if(exists){ alert("Already in your library"); return; }

 const type=document.getElementById("type").value;

 library.push({
   id:Date.now(),
   title,
   type,
   season:Number(document.getElementById("season").value)||1,
   episode:Number(document.getElementById("episode").value)||1,
   status:type==="movie"?"completed":"watching",
   watchedCount:1,
   lastUpdated:Date.now()
 });

 save();

 document.getElementById("title").value="";
 document.getElementById("season").value="";
 document.getElementById("episode").value="";

 closeModal();
 render();
}

function nextEpisode(id){
 const item=library.find(x=>x.id===id);
 if(!item) return;
 item.episode++;
 item.lastUpdated=Date.now();
 save();
 render();
}

function completeItem(id){
 const item=library.find(x=>x.id===id);
 if(!item) return;
 item.status="completed";
 item.lastUpdated=Date.now();
 save();
 render();
}

function rewatch(id){
 const item=library.find(x=>x.id===id);
 if(!item) return;

 item.watchedCount++;

 if(item.type==="show"){
   item.status="watching";
   item.season=1;
   item.episode=1;
 }

 item.lastUpdated=Date.now();
 save();
 render();
}

function deleteItem(id){
 if(!confirm("Delete item?")) return;
 library=library.filter(x=>x.id!==id);
 save();
 render();
}

function switchTab(tab,btn){
 currentTab=tab;
 document.querySelectorAll(".tab").forEach(t=>t.classList.remove("active"));
 btn.classList.add("active");
 render();
}

function card(item){
 return `
 <div class="card">
   <div class="title">${item.title}</div>
   <div class="meta">Watched ${item.watchedCount} time(s)</div>
   ${item.type==="show" ? `<div class="meta">S${item.season} • E${item.episode}</div>` : ``}

   ${currentTab==="watching" ? `
     <button class="primary" onclick="nextEpisode(${item.id})">▶ Next Episode</button>
     <button onclick="completeItem(${item.id})">✓ Complete</button>
   ` : ``}

   ${currentTab==="history" ? `
     <button onclick="rewatch(${item.id})">↺ Rewatch</button>
   ` : ``}

   <button class="danger" onclick="deleteItem(${item.id})">Delete</button>
 </div>`;
}

function render(){
 const q=document.getElementById("search").value.toLowerCase();
 let items=[];

 if(currentTab==="watching"){
   items=library.filter(x=>x.status==="watching");
 } else if(currentTab==="movies"){
   items=library.filter(x=>x.type==="movie");
 } else {
   items=library.filter(x=>x.status==="completed");
 }

 items=items
 .filter(x=>x.title.toLowerCase().includes(q))
 .sort((a,b)=>b.lastUpdated-a.lastUpdated);

 document.getElementById("content").innerHTML=items.length
 ? `<div class="grid">${items.map(card).join("")}</div>`
 : `<div class="empty">Nothing here yet</div>`;
}

render();
</script>

</body>
</html>
