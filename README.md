
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090611">
<meta name="description" content="RAPZONE — polski rap w jednym miejscu. Raperzy, albumy, rankingi, muzyka i społeczność.">
<title>RAPZONE 5.0 — Polski Rap</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

:root{
 --bg:#090611;
 --panel:#120d20;
 --panel2:#1a1230;
 --text:#f7f2ff;
 --muted:#a89bbd;
 --purple:#9b5cff;
 --pink:#e14cff;
 --border:#302044;
 --shadow:0 12px 45px #0008;
}
body.light{
 --bg:#f4effb;
 --panel:#fff;
 --panel2:#eee5fa;
 --text:#20152c;
 --muted:#72647e;
 --border:#d9cbe8;
 --shadow:0 12px 35px #49306018;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 margin:0;
 background:
 radial-gradient(ellipse at 15% 0%,#6e24aa22,transparent 35%),
 radial-gradient(ellipse at 90% 30%,#b22cff15,transparent 35%),
 var(--bg);
 color:var(--text);
 font-family:Inter,Arial,sans-serif;
 transition:.25s;
}
button,input,select{font:inherit}
button{cursor:pointer}
a{color:inherit;text-decoration:none}
button:focus-visible,a:focus-visible,input:focus-visible{
 outline:2px solid var(--pink);outline-offset:3px
}
.topbar{
 position:sticky;top:0;z-index:20;
 background:#0b0714eF;
 backdrop-filter:blur(16px);
 border-bottom:1px solid var(--border);
}
.light .topbar{background:#ffffffed}
.nav{
 max-width:1250px;margin:auto;padding:15px 22px;
 display:flex;align-items:center;justify-content:space-between;
 gap:18px;flex-wrap:wrap
}
.logo{
 font-size:26px;font-weight:900;letter-spacing:2px;
 background:linear-gradient(90deg,#fff,#bd75ff,#ed63f6);
 -webkit-background-clip:text;color:transparent
}
.logo span{font-size:11px;display:block;letter-spacing:5px;color:var(--muted)}
.navlinks{display:flex;gap:17px;flex-wrap:wrap;align-items:center}
.navlinks a{font-size:13px;color:var(--muted);font-weight:700}
.navlinks a:hover{color:var(--pink)}
.smallbtn,.primary,.secondary{
 border:1px solid var(--border);border-radius:11px;
 padding:10px 14px;background:var(--panel2);color:var(--text);
 font-weight:700;transition:.2s
}
.smallbtn:hover,.secondary:hover{border-color:var(--purple);transform:translateY(-2px)}
.primary{
 background:linear-gradient(100deg,#853be7,#c23fe0);
 border:0;color:white
}
.primary:hover{filter:brightness(1.13);transform:translateY(-2px)}
.container{max-width:1250px;margin:auto;padding:25px 22px}
.hero{
 min-height:390px;padding:60px 30px;border-radius:26px;
 border:1px solid #633b87;
 background:
 linear-gradient(110deg,#160b29ed,#291044d9),
 radial-gradient(circle at 80% 30%,#bd42e9,transparent 45%);
 box-shadow:0 0 65px #8a35d022;
 position:relative;overflow:hidden
}
.hero:after{
 content:"RZ";position:absolute;right:5%;top:0;
 font-size:230px;font-weight:900;color:#ffffff09;
 pointer-events:none
}
.eyebrow{color:#d39bff;font-weight:800;letter-spacing:4px;font-size:12px}
.hero h1{font-size:clamp(38px,7vw,76px);line-height:1.02;margin:18px 0}
.gradient{
 background:linear-gradient(90deg,#bb7cff,#f17cff);
 -webkit-background-clip:text;color:transparent
}
.hero p{color:#d0c0e0;max-width:580px;line-height:1.8}
.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:25px}
.section{margin-top:48px}
.sectionhead{
 display:flex;align-items:end;justify-content:space-between;
 gap:15px;margin-bottom:20px;flex-wrap:wrap
}
h2{font-size:25px;margin:0}
.sub{color:var(--muted);font-size:13px;margin-top:7px}
.grid{
 display:grid;grid-template-columns:repeat(auto-fill,minmax(175px,1fr));
 gap:17px
}
.card{
 background:var(--panel);border:1px solid var(--border);
 border-radius:17px;overflow:hidden;transition:.25s;
 box-shadow:var(--shadow)
}
.card:hover{transform:translateY(-5px);border-color:#9c55d6}
.artist-art{
 aspect-ratio:1/1;display:grid;place-items:center;
 background:linear-gradient(135deg,#251039,#7026a2,#d34dd0);
 font-size:55px;font-weight:900;color:#ffffffc9;
 position:relative;overflow:hidden
}
.artist-art:after{
 content:"RAPZONE";position:absolute;bottom:12px;right:12px;
 font-size:9px;letter-spacing:3px;color:#ffffff88
}
.cardbody{padding:14px}
.card h3{margin:0 0 7px;font-size:15px}
.card p{color:var(--muted);font-size:12px;margin:0 0 13px}
.cardbuttons{display:flex;gap:7px}
.cardbuttons button{flex:1}
.searchbar{
 width:100%;padding:14px 16px;border:1px solid var(--border);
 border-radius:13px;background:var(--panel);color:var(--text)
}
.filters{display:flex;gap:9px;flex-wrap:wrap;margin:15px 0}
.pill{
 padding:8px 13px;border:1px solid var(--border);
 border-radius:30px;background:var(--panel);color:var(--muted);
 font-size:12px;font-weight:700
}
.pill.active{background:#7135a3;color:white;border-color:#a45be0}
.stats{
 display:grid;grid-template-columns:repeat(4,1fr);gap:13px
}
.stat{
 background:var(--panel);border:1px solid var(--border);
 padding:20px;border-radius:15px
}
.stat strong{font-size:26px;display:block}
.stat span{font-size:12px;color:var(--muted)}
.featuregrid{
 display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:15px
}
.feature{
 padding:22px;border:1px solid var(--border);
 background:var(--panel);border-radius:17px
}
.feature .emoji{font-size:28px}
.feature h3{margin:13px 0 8px}
.feature p{font-size:13px;color:var(--muted);line-height:1.7}
.panel{
 padding:22px;border:1px solid var(--border);
 background:var(--panel);border-radius:18px
}
.rankrow{
 display:flex;align-items:center;gap:14px;padding:13px 0;
 border-bottom:1px solid var(--border)
}
.rankrow:last-child{border:0}
.ranknum{font-weight:900;color:var(--purple);width:25px}
.rankname{flex:1;font-weight:800}
.rankvotes{font-size:12px;color:var(--muted)}
.modal{
 position:fixed;inset:0;z-index:50;background:#000b;
 display:none;align-items:center;justify-content:center;padding:18px
}
.modal.open{display:flex}
.modalbox{
 width:min(760px,100%);max-height:90vh;overflow:auto;
 background:var(--panel);border:1px solid var(--border);
 border-radius:22px;padding:25px;box-shadow:var(--shadow)
}
.modalhead{display:flex;justify-content:space-between;align-items:center;gap:12px}
.close{font-size:23px;background:none;border:0;color:var(--text)}
.profilehero{
 display:flex;gap:20px;align-items:center;margin:20px 0;flex-wrap:wrap
}
.profileavatar{
 width:115px;height:115px;border-radius:20px;
 display:grid;place-items:center;font-size:43px;font-weight:900;
 background:linear-gradient(135deg,#6524a0,#d44fd1)
}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:20px 0}
.tabcontent{line-height:1.7;color:var(--muted)}
.songrow{
 display:flex;align-items:center;justify-content:space-between;
 gap:10px;padding:12px 0;border-bottom:1px solid var(--border)
}
.songrow a{font-size:12px;color:#c58bff}
.songrow strong{font-size:13px}
.spotify{
 width:100%;height:355px;border:0;border-radius:15px;
 background:#15101d
}
.quizquestion{font-size:19px;font-weight:800;margin:20px 0}
.answers{display:grid;gap:10px}
.answers button{text-align:left}
.feedback{margin-top:15px;font-weight:700}
.newsitem{
 padding:17px;border-bottom:1px solid var(--border)
}
.newsitem:last-child{border:0}
.newsitem p{color:var(--muted);font-size:13px;line-height:1.6}
.footer{
 border-top:1px solid var(--border);margin-top:65px;
 padding:35px 20px;text-align:center;color:var(--muted);
 font-size:12px;line-height:2
}
.empty{padding:30px;text-align:center;color:var(--muted)}
.hidden{display:none!important}
@media(max-width:650px){
 .nav{justify-content:center}
 .navlinks{justify-content:center}
 .hero{padding:40px 22px}
 .stats{grid-template-columns:repeat(2,1fr)}
 .container{padding:18px 14px}
 .hero:after{font-size:130px}
}
</style>
</head>
<body>
<header class="topbar">
 <nav class="nav">
  <a class="logo" href="#home">RAPZONE<span>POLSKI RAP • 5.0</span></a>
  <div class="navlinks">
   <a href="#home">START</a>
   <a href="#artists">RAPERZY</a>
   <a href="#rankings">RANKINGI</a>
   <a href="#music">MUZYKA</a>
   <a href="#community">SPOŁECZNOŚĆ</a>
   <a href="#quiz">QUIZ</a>
  </div>
  <button class="smallbtn" id="themeBtn" aria-label="Zmień motyw">☀️</button>
 </nav>
</header>

<main class="container">
<section class="hero" id="home">
 <div class="eyebrow">WITAJ W RAPZONE 5.0</div>
 <h1>CAŁY POLSKI RAP.<br><span class="gradient">JEDNO MIEJSCE.</span></h1>
 <p>Odkrywaj wykonawców, sprawdzaj albumy, twórz listę ulubionych i poznawaj polską scenę rapową.</p>
 <div class="actions">
  <a class="primary" style="padding:13px 18px" href="#artists">ODKRYWAJ RAPERÓW</a>
  <a class="secondary" style="padding:13px 18px" href="#music">ODTWÓRZ MUZYKĘ</a>
 </div>
</section>

<section class="section">
 <div class="stats">
  <div class="stat"><strong id="artistCount">33</strong><span>WYKONAWCÓW</span></div>
  <div class="stat"><strong id="favoriteCount">0</strong><span>ULUBIONYCH</span></div>
  <div class="stat"><strong id="voteCount">0</strong><span>ODDANYCH GŁOSÓW</span></div>
  <div class="stat"><strong>5.0</strong><span>WERSJA RAPZONE</span></div>
 </div>
</section>

<section class="section" id="artists">
 <div class="sectionhead">
  <div><h2>🎤 Odkrywaj raperów</h2><div class="sub">Wybierz wykonawcę i poznaj jego muzykę.</div></div>
  <button class="secondary" onclick="randomArtist()">🎲 Losuj rapera</button>
 </div>
 <input id="artistSearch" class="searchbar" placeholder="🔎 Szukaj rapera..." autocomplete="off">
 <div class="filters" id="artistFilters">
  <button class="pill active" data-filter="all">Wszyscy</button>
  <button class="pill" data-filter="popular">Popularni</button>
  <button class="pill" data-filter="favorites">Ulubieni</button>
 </div>
 <div class="grid" id="artistGrid"></div>
 <div class="empty hidden" id="artistEmpty">Nie znaleziono wykonawców.</div>
</section>

<section class="section" id="rankings">
 <div class="sectionhead">
  <div><h2>🏆 Ranking RAPZONE</h2><div class="sub">Głosuj na swoich ulubionych wykonawców.</div></div>
 </div>
 <div class="panel">
  <p class="sub">Głosy są zapisywane tylko w tej przeglądarce. Nie jest to globalny ranking.</p>
  <div id="rankingList"></div>
 </div>
</section>

<section class="section" id="music">
 <div class="sectionhead">
  <div><h2>🎧 Strefa muzyki</h2><div class="sub">Posłuchaj playlisty i odkrywaj nowe kawałki.</div></div>
 </div>
 <div class="panel">
  <h3>🔥 Twoja playlista Spotify</h3>
  <p class="sub">Odtwarzanie playlisty wymaga dostępu do Spotify.</p>
  <iframe class="spotify"
   src="https://open.spotify.com/embed/playlist/0eQerlPm2Yy9eUHCm57Ye6?utm_source=generator"
   allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
   loading="lazy" title="Playlista RAPZONE Spotify"></iframe>
 </div>
 <div class="featuregrid" style="margin-top:15px">
  <div class="feature"><div class="emoji">🔍</div><h3>Spotify</h3><p>Znajdź albumy i utwory w katalogu Spotify.</p><a class="primary" style="display:inline-block;padding:10px" href="https://open.spotify.com/search/polski%20rap" target="_blank" rel="noopener">Otwórz Spotify</a></div>
  <div class="feature"><div class="emoji">▶️</div><h3>YouTube</h3><p>Wyszukaj teledyski i oficjalne kanały wykonawców.</p><a class="primary" style="display:inline-block;padding:10px" href="https://www.youtube.com/results?search_query=polski+rap" target="_blank" rel="noopener">Otwórz YouTube</a></div>
  <div class="feature"><div class="emoji">🍎</div><h3>Apple Music</h3><p>Odkrywaj muzykę na platformie Apple.</p><a class="primary" style="display:inline-block;padding:10px" href="https://music.apple.com/pl/browse" target="_blank" rel="noopener">Otwórz Apple Music</a></div>
 </div>
</section>

<section class="section" id="community">
 <div class="sectionhead">
  <div><h2>🌌 Strefa społeczności</h2><div class="sub">Twoje miejsce do organizowania muzycznych odkryć.</div></div>
 </div>
 <div class="featuregrid">
  <div class="feature"><div class="emoji">💜</div><h3>Ulubieni wykonawcy</h3><p>Zapisuj artystów, których słuchasz najczęściej.</p><button class="secondary" onclick="showFavorites()">Zobacz ulubionych</button></div>
  <div class="feature"><div class="emoji">🎲</div><h3>Losowanie rapera</h3><p>Nie wiesz, czego posłuchać? Wylosuj wykonawcę.</p><button class="secondary" onclick="randomArtist()">Losuj</button></div>
  <div class="feature"><div class="emoji">📊</div><h3>Twój ranking</h3><p>Oddawaj głosy i twórz własną listę ulubionych.</p><a class="secondary" style="display:inline-block" href="#rankings">Przejdź do rankingu</a></div>
 </div>
 <div class="panel" style="margin-top:16px">
  <h3>📝 Twoja notatka muzyczna</h3>
  <p class="sub">Zapisz, czego chcesz posłuchać później. Notatka pozostaje w tej przeglądarce.</p>
  <textarea id="musicNote" class="searchbar" rows="4" placeholder="Np. sprawdzić nowy album..."></textarea>
  <button class="primary" style="margin-top:10px" onclick="saveNote()">Zapisz notatkę</button>
  <span id="noteStatus" class="sub"></span>
 </div>
</section>

<section class="section" id="quiz">
 <div class="sectionhead">
  <div><h2>🧠 Quiz polskiego rapu</h2><div class="sub">Sprawdź swoją wiedzę.</div></div>
 </div>
 <div class="panel">
  <div id="quizArea"></div>
 </div>
</section>

<section class="section" id="news">
 <div class="sectionhead">
  <div><h2>📰 RAPZONE NEWS</h2><div class="sub">Miejsce na aktualności ze świata rapu.</div></div>
 </div>
 <div class="panel">
  <div class="newsitem">
   <strong>🎵 Polska scena rapowa</strong>
   <p>Sprawdzaj premiery, koncerty i wydarzenia na oficjalnych stronach artystów.</p>
   <a href="https://www.youtube.com/results?search_query=polski+rap+nowo%C5%9Bci" target="_blank" rel="noopener">Szukaj nowości →</a>
  </div>
  <div class="newsitem">
   <strong>💿 Nowe wydawnictwa</strong>
   <p>Odkrywaj najnowsze albumy i single polskich wykonawców.</p>
   <a href="https://open.spotify.com/search/new%20polish%20rap" target="_blank" rel="noopener">Sprawdź muzykę →</a>
  </div>
  <div class="newsitem">
   <strong>📅 Kalendarz premier</strong>
   <p>W tej sekcji możesz dodawać własne informacje o zapowiedzianych wydawnictwach.</p>
  </div>
 </div>
</section>

<section class="section" id="tools">
 <div class="sectionhead"><div><h2>✨ Więcej w RAPZONE</h2><div class="sub">Dodatkowe narzędzia dla fanów rapu.</div></div></div>
 <div class="featuregrid">
  <div class="feature"><div class="emoji">❤️</div><h3>Moja kolekcja</h3><p>Wróć do zapisanych artystów.</p><button class="secondary" onclick="showFavorites()">Otwórz kolekcję</button></div>
  <div class="feature"><div class="emoji">🎤</div><h3>Rap na dziś</h3><p>Wybierz losowego wykonawcę do odkrycia.</p><button class="secondary" onclick="randomArtist()">Wylosuj</button></div>
  <div class="feature"><div class="emoji">🔎</div><h3>Wyszukiwarka muzyki</h3><p>Szukaj artystów na platformach streamingowych.</p><input id="musicSearch" class="searchbar" placeholder="Wpisz wykonawcę lub utwór"><button class="primary" style="margin-top:9px" onclick="searchMusic()">Szukaj</button></div>
 </div>
</section>
</main>

<footer class="footer">
 <div class="logo">RAPZONE 5.0</div>
 Polski rap • Muzyka • Artyści • Społeczność
 <p>Fanowski projekt. RAPZONE nie jest oficjalnie powiązane z wymienionymi artystami ani platformami muzycznymi.</p>
 <p>© <span id="year"></span> RAPZONE. Wszystkie prawa do muzyki i okładek należą do ich właścicieli.</p>
</footer>

<div class="modal" id="artistModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
 <div class="modalbox">
  <div class="modalhead">
   <strong>RAPZONE ARTIST PROFILE</strong>
   <button class="close" onclick="closeModal()" aria-label="Zamknij">×</button>
  </div>
  <div id="profileContent"></div>
 </div>
</div>

<script>
"use strict";

const artists=[
 ["Mata","Młody Matczak","popular"],
 ["Malik Montana","GM2L","popular"],
 ["White 2115","SBM Label","popular"],
 ["Żabson","Internaziomale","popular"],
 ["Sentino","Solo"],
 ["Young Igi","OIO"],
 ["Bedoes 2115","2115"],
 ["Major SPZ","Rap"],
 ["Majki","Rap"],
 ["Cypis","Rap"],
 ["Tax Free","Rap"],
 ["Kazior","Rap"],
 ["730 Huncho","Rap"],
 ["OIO","Kolektyw"],
 ["Kubi Producent","Producent"],
 ["Białas","SBM"],
 ["Lanek","Producent"],
 ["Otsochodzi","Rap"],
 ["Gang Albanii","Projekt"],
 ["Kaz Bałagane","Rap"],
 ["Sobel","Rap","popular"],
 ["Oki","Rap","popular"],
 ["Taco Hemingway","Rap","popular"],
 ["Szpaku","GUGU","popular"],
 ["Kukon","Rap"],
 ["Gibbs","Rap"],
 ["Chivas","Rap"],
 ["Fukaj","Rap"],
 ["Jan-rapowanie","Rap"],
 ["Bambi","Rap"],
 ["Young Leosia","Rap"],
 ["Avi","Rap"],
 ["PRO8L3M","Duet"]
].map((a,i)=>({id:i,name:a[0],tag:a[1],popular:a[2]==="popular"}));

const $=id=>document.getElementById(id);
const read=(key,fallback)=>{try{return JSON.parse(localStorage.getItem(key))??fallback}catch{return fallback}};
const write=(key,value)=>localStorage.setItem(key,JSON.stringify(value));

let favorites=read("rz_favorites",[]);
let votes=read("rz_votes",{});
let activeFilter="all";
let currentArtist=null;

function safeText(value){
 return String(value).replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}
function artistInitial(name){
 return name.split(/[\s-]/).map(x=>x[0]||"").join("").slice(0,3).toUpperCase();
}
function renderArtists(){
 const query=$("artistSearch").value.trim().toLowerCase();
 let list=artists.filter(a=>a.name.toLowerCase().includes(query));
 if(activeFilter==="popular")list=list.filter(a=>a.popular);
 if(activeFilter==="favorites")list=list.filter(a=>favorites.includes(a.id));
 $("artistGrid").innerHTML=list.map(a=>`
 <article class="card">
  <div class="artist-art">${safeText(artistInitial(a.name))}</div>
  <div class="cardbody">
   <h3>${safeText(a.name)}</h3>
   <p>${safeText(a.tag)}</p>
   <div class="cardbuttons">
    <button class="primary" onclick="openArtist(${a.id})">Profil</button>
    <button class="secondary" onclick="toggleFavorite(${a.id})" aria-label="Dodaj do ulubionych">${favorites.includes(a.id)?"💜":"♡"}</button>
   </div>
  </div>
 </article>`).join("");
 $("artistEmpty").classList.toggle("hidden",list.length!==0);
 $("artistCount").textContent=artists.length;
 $("favoriteCount").textContent=favorites.length;
 $("voteCount").textContent=Object.values(votes).reduce((a,b)=>a+b,0);
}
function toggleFavorite(id){
 favorites=favorites.includes(id)?favorites.filter(x=>x!==id):[...favorites,id];
 write("rz_favorites",favorites);
 renderArtists();
 if(currentArtist===id)renderProfile();
}
function showFavorites(){
 activeFilter="favorites";
 document.querySelectorAll("#artistFilters button").forEach(b=>b.classList.toggle("active",b.dataset.filter==="favorites"));
 renderArtists();
 location.hash="artists";
}
function randomArtist(){
 const a=artists[Math.floor(Math.random()*artists.length)];
 openArtist(a.id);
}
function openArtist(id){
 currentArtist=id;
 renderProfile();
 $("artistModal").classList.add("open");
 document.body.style.overflow="hidden";
}
function closeModal(){
 $("artistModal").classList.remove("open");
 document.body.style.overflow="";
 currentArtist=null;
}
function renderProfile(){
 const a=artists.find(x=>x.id===currentArtist);
 if(!a)return;
 const q=encodeURIComponent(a.name+" polski rap");
 $("profileContent").innerHTML=`
 <div class="profilehero">
  <div class="profileavatar">${safeText(artistInitial(a.name))}</div>
  <div>
   <h2 id="modalTitle">${safeText(a.name)}</h2>
   <p class="sub">${safeText(a.tag)} • polska scena muzyczna</p>
   <button class="secondary" onclick="toggleFavorite(${a.id})">${favorites.includes(a.id)?"💜 Usuń z ulubionych":"♡ Dodaj do ulubionych"}</button>
  </div>
 </div>
 <div class="tabs">
  <button class="pill active" onclick="profileTab('about',this)">Informacje</button>
  <button class="pill" onclick="profileTab('music',this)">Muzyka</button>
  <button class="pill" onclick="profileTab('links',this)">Platformy</button>
 </div>
 <div class="tabcontent" id="profileTabContent">
  <h3>O wykonawcy</h3>
  <p>${safeText(a.name)} — sprawdź jego muzykę, wydawnictwa i materiały na platformach streamingowych.</p>
  <p>RAPZONE nie pobiera automatycznie oficjalnej biografii wykonawcy.</p>
 </div>`;
}
function profileTab(tab,button){
 document.querySelectorAll(".tabs .pill").forEach(b=>b.classList.remove("active"));
 button.classList.add("active");
 const a=artists.find(x=>x.id===currentArtist);
 if(!a)return;
 const q=encodeURIComponent(a.name+" polski rap");
 const target=$("profileTabContent");
 if(tab==="about"){
  target.innerHTML=`<h3>O wykonawcy</h3><p>${safeText(a.name)} — poznaj jego twórczość i sprawdź dostępne wydawnictwa.</p><p>Informacje o karierze można uzupełnić w danych strony.</p>`;
 }
 if(tab==="music"){
  target.innerHTML=`
   <h3>Odkryj muzykę ${safeText(a.name)}</h3>
   <div class="songrow"><strong>Utwory i albumy</strong><a target="_blank" rel="noopener" href="https://open.spotify.com/search/${q}">Spotify →</a></div>
   <div class="songrow"><strong>Teledyski</strong><a target="_blank" rel="noopener" href="https://www.youtube.com/results?search_query=${q}">YouTube →</a></div>
   <div class="songrow"><strong>Wydawnictwa</strong><a target="_blank" rel="noopener" href="https://music.apple.com/pl/search?term=${q}">Apple Music →</a></div>`;
 }
 if(tab==="links"){
  target.innerHTML=`
   <h3>Platformy muzyczne</h3>
   <p><a target="_blank" rel="noopener" href="https://open.spotify.com/search/${q}">🟢 Spotify — ${safeText(a.name)}</a></p>
   <p><a target="_blank" rel="noopener" href="https://www.youtube.com/results?search_query=${q}">▶ YouTube — ${safeText(a.name)}</a></p>
   <p><a target="_blank" rel="noopener" href="https://music.apple.com/pl/search?term=${q}">🍎 Apple Music — ${safeText(a.name)}</a></p>`;
 }
}
function vote(id){
 votes[id]=(votes[id]||0)+1;
 write("rz_votes",votes);
 renderRanking();
 renderArtists();
}
function renderRanking(){
 const sorted=[...artists].sort((a,b)=>(votes[b.id]||0)-(votes[a.id]||0));
 $("rankingList").innerHTML=sorted.slice(0,10).map((a,i)=>`
 <div class="rankrow">
  <span class="ranknum">#${i+1}</span>
  <span class="rankname">${safeText(a.name)}</span>
  <span class="rankvotes">${votes[a.id]||0} głosów</span>
  <button class="smallbtn" onclick="vote(${a.id})">+ Głos</button>
 </div>`).join("");
}
function searchMusic(){
 const value=$("musicSearch").value.trim();
 if(!value)return alert("Wpisz nazwę wykonawcy lub utworu.");
 window.open("https://open.spotify.com/search/"+encodeURIComponent(value),"_blank","noopener");
}
function saveNote(){
 write("rz_note",$("musicNote").value);
 $("noteStatus").textContent=" ✓ Zapisano lokalnie";
}
$("musicNote").value=localStorage.getItem("rz_note")||"";
$("artistSearch").addEventListener("input",renderArtists);
$("artistFilters").addEventListener("click",e=>{
 const button=e.target.closest("button[data-filter]");
 if(!button)return;
 activeFilter=button.dataset.filter;
 document.querySelectorAll("#artistFilters button").forEach(b=>b.classList.toggle("active",b===button));
 renderArtists();
});
$("themeBtn").addEventListener("click",()=>{
 document.body.classList.toggle("light");
 localStorage.setItem("rz_theme",document.body.classList.contains("light")?"light":"dark");
 $("themeBtn").textContent=document.body.classList.contains("light")?"🌙":"☀️";
});
if(localStorage.getItem("rz_theme")==="light"){
 document.body.classList.add("light");
 $("themeBtn").textContent="🌙";
}
$("artistModal").addEventListener("click",e=>{
 if(e.target===$("artistModal"))closeModal();
});
document.addEventListener("keydown",e=>{
 if(e.key==="Escape")closeModal();
});

const questions=[
 {q:"Który wykonawca wydał album „100 dni do matury”?",a:["Mata","Oki","Sobel","Żabson"],correct:0},
 {q:"Który z wymienionych projektów jest duetem?",a:["PRO8L3M","Bambi","Fukaj","Gibbs"],correct:0},
 {q:"Z którym kolektywem kojarzony jest Bedoes 2115?",a:["2115","OIO","GM2L","GUGU"],correct:0},
 {q:"Kto jest producentem muzycznym z tej listy?",a:["Kubi Producent","Taco Hemingway","Bambi","Szpaku"],correct:0},
 {q:"Który artysta nagrywa pod pseudonimem Young Leosia?",a:["Young Leosia","White 2115","Kaz Bałagane","Avi"],correct:0}
];
let quizIndex=0,quizScore=0,answered=false;
function renderQuiz(){
 const q=questions[quizIndex];
 $("quizArea").innerHTML=`
 <div class="sub">PYTANIE ${quizIndex+1} / ${questions.length} • WYNIK: ${quizScore}</div>
 <div class="quizquestion">${safeText(q.q)}</div>
 <div class="answers">${q.a.map((a,i)=>`<button class="secondary" onclick="answerQuiz(${i})">${safeText(a)}</button>`).join("")}</div>
 <div id="quizFeedback" class="feedback"></div>
 <button id="quizNext" class="primary hidden" style="margin-top:17px" onclick="nextQuestion()">${quizIndex===questions.length-1?"Zobacz wynik":"Następne pytanie →"}</button>`;
 answered=false;
}
function answerQuiz(index){
 if(answered)return;
 answered=true;
 const correct=questions[quizIndex].correct;
 if(index===correct){
  quizScore++;
  $("quizFeedback").textContent="✅ Dobra odpowiedź!";
 }else{
  $("quizFeedback").textContent="❌ Poprawna odpowiedź: "+questions[quizIndex].a[correct];
 }
 $("quizNext").classList.remove("hidden");
}
function nextQuestion(){
 quizIndex++;
 if(quizIndex>=questions.length){
  $("quizArea").innerHTML=`
   <h2>🏁 Koniec quizu!</h2>
   <p>Twój wynik: <strong>${quizScore}/${questions.length}</strong></p>
   <button class="primary" onclick="restartQuiz()">Zagraj ponownie</button>`;
  return;
 }
 renderQuiz();
}
function restartQuiz(){quizIndex=0;quizScore=0;renderQuiz()}
window.answerQuiz=answerQuiz;
window.nextQuestion=nextQuestion;
window.restartQuiz=restartQuiz;
window.vote=vote;
window.openArtist=openArtist;
window.closeModal=closeModal;
window.toggleFavorite=toggleFavorite;
window.randomArtist=randomArtist;
window.showFavorites=showFavorites;
window.profileTab=profileTab;
window.saveNote=saveNote;
window.searchMusic=searchMusic;

$("year").textContent=new Date().getFullYear();
renderArtists();
renderRanking();
renderQuiz();
</script>
</body>
</html>
