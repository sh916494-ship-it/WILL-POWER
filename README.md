<!-- Top 15 Football Players - Mobile Friendly HTML
     - Mobile-first responsive single-file page
     - Each player card has a football button that opens a details modal
     - Images use placeholder service; replace URLs with real photos when ready
-->
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Top 15 Football Players</title>
  <style>
    /* Mobile-first styles */
    :root{--bg:#0f172a;--card:#0b1220;--accent:#f59e0b;--muted:#94a3b8}
    html,body{height:100%;margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial}
    body{background:linear-gradient(180deg,#071029 0%, #071833 100%);color:#e6eef8;-webkit-font-smoothing:antialiased}
    .app{max-width:720px;margin:0 auto;padding:16px}
    header{display:flex;align-items:center;gap:12px}
    header h1{font-size:20px;margin:0}
    .grid{display:grid;grid-template-columns:1fr;gap:12px;margin-top:12px}
    .card{background:rgba(255,255,255,0.03);border-radius:12px;padding:12px;display:flex;gap:10px;align-items:center}
    .thumb{width:90px;height:70px;border-radius:8px;object-fit:cover;flex-shrink:0}
    .meta{flex:1;overflow:hidden}
    .meta h3{margin:0;font-size:16px;line-height:1}
    .meta p{margin:6px 0 0 0;font-size:12px;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
    .btn-foot{background:transparent;border:0;cursor:pointer;padding:8px;border-radius:999px;width:44px;height:44px;display:inline-flex;align-items:center;justify-content:center}
    .btn-foot:active{transform:scale(0.97)}
    .football-emoji{font-size:20px}

    /* Modal */
    .modal-backdrop{position:fixed;inset:0;background:rgba(2,6,23,0.6);display:none;align-items:flex-end}
    .modal{width:100%;max-height:88vh;background:linear-gradient(180deg,#061226,#071633);border-top-left-radius:16px;border-top-right-radius:16px;padding:16px;color:#eaf4ff;overflow:auto}
    .modal .close{float:right;background:transparent;border:0;color:#cbd5e1;font-size:18px;padding:6px}
    .detail-img{width:100%;height:220px;object-fit:cover;border-radius:12px}
    .detail h2{margin:10px 0 4px}
    .detail p{margin:6px 0;color:var(--muted)}
    .stats{display:flex;gap:8px;margin-top:10px}
    .stat{background:rgba(255,255,255,0.03);padding:8px;border-radius:8px;flex:1;text-align:center}

    /* Footer info */
    footer{margin-top:16px;text-align:center;color:var(--muted);font-size:12px}

    /* Larger screens */
    @media(min-width:600px){.grid{grid-template-columns:repeat(2,1fr)}.thumb{width:110px;height:80px}}
  </style>
</head>
<body>
  <div class="app">
    <header>
      <img src="https://via.placeholder.com/40x40?text=FC" alt="logo" style="width:40px;height:40px;border-radius:8px;object-fit:cover">
      <div>
        <h1>Top 15 Football Players</h1>
        <div style="font-size:12px;color:var(--muted)">Tap the football button to view details</div>
      </div>
    </header>

    <main class="grid" id="playersGrid">
      <!-- Player cards inserted here -->
    </main>

    <footer>Made for mobile • Replace placeholder images with real photos as needed</footer>
  </div>

  <!-- Modal -->
  <div class="modal-backdrop" id="modalBackdrop">
    <div class="modal" role="dialog" aria-modal="true" id="playerModal">
      <button class="close" id="closeModal">✕</button>
      <img src="" alt="player photo" class="detail-img" id="modalImg">
      <div class="detail">
        <h2 id="modalName">Player Name</h2>
        <p id="modalShort">Short tagline or position</p>
        <div class="stats">
          <div class="stat"><strong id="statGoals">0</strong><div style="font-size:12px;color:var(--muted)">Goals</div></div>
          <div class="stat"><strong id="statAssists">0</strong><div style="font-size:12px;color:var(--muted)">Assists</div></div>
          <div class="stat"><strong id="statCaps">0</strong><div style="font-size:12px;color:var(--muted)">Caps</div></div>
        </div>
        <p id="modalBio" style="margin-top:12px;color:#dbeafe;font-size:14px"></p>
      </div>
    </div>
  </div>

  <script>
    // Player data (15 players) - replace images and stats with real data if you like
    const players = [
      {id:1,name:'Lionel Messi',pos:'Forward (RW/CF)',img:'https://via.placeholder.com/800x600?text=Lionel+Messi',goals:800,assists:350,caps:172,bio:'Argentinian legend, Ballon d\'Or winner; exceptional dribbling and playmaking.'},
      {id:2,name:'Cristiano Ronaldo',pos:'Forward (LW/ST)',img:'https://via.placeholder.com/800x600?text=Cristiano+Ronaldo',goals:820,assists:230,caps:196,bio:'Portuguese superstar, goal scorer with incredible athleticism and longevity.'},
      {id:3,name:'Kylian Mbappé',pos:'Forward (LW/ST)',img:'https://via.placeholder.com/800x600?text=Kylian+Mbapp%C3%A9',goals:250,assists:120,caps:75,bio:'French speedster, clinical finisher, one of the brightest young stars.'},
      {id:4,name:'Neymar Jr.',pos:'Forward (LW)',img:'https://via.placeholder.com/800x600?text=Neymar+Jr',goals:350,assists:220,caps:120,bio:'Brazilian playmaker with flair, creativity and superb dribbling.'},
      {id:5,name:'Robert Lewandowski',pos:'Forward (ST)',img:'https://via.placeholder.com/800x600?text=Robert+Lewandowski',goals:500,assists:110,caps:120,bio:'Polish striker known for positioning, finishing and consistency.'},
      {id:6,name:'Erling Haaland',pos:'Forward (ST)',img:'https://via.placeholder.com/800x600?text=Erling+Haaland',goals:220,assists:50,caps:40,bio:'Norwegian powerhouse striker with unbelievable goal rate.'},
      {id:7,name:'Luka Modrić',pos:'Midfielder',img:'https://via.placeholder.com/800x600?text=Luka+Modri%C4%87',goals:80,assists:190,caps:150,bio:'Croatian maestro, excellent vision and control in midfield.'},
      {id:8,name:'Mohamed Salah',pos:'Forward (RW)',img:'https://via.placeholder.com/800x600?text=Mohamed+Salah',goals:300,assists:140,caps:110,bio:'Egyptian winger with pace and clinical finishing for club and country.'},
      {id:9,name:'Kevin De Bruyne',pos:'Midfielder',img:'https://via.placeholder.com/800x600?text=Kevin+De+Bruyne',goals:120,assists:250,caps:95,bio:'Belgian playmaker, world-class passing and vision.'},
      {id:10,name:'Harry Kane',pos:'Forward (ST)',img:'https://via.placeholder.com/800x600?text=Harry+Kane',goals:280,assists:110,caps:80,bio:'English striker excellent at finishing and link-up play.'},
      {id:11,name:'Karim Benzema',pos:'Forward (ST)',img:'https://via.placeholder.com/800x600?text=Karim+Benzema',goals:330,assists:140,caps:90,bio:'French forward with smart movement, strong technical skills.'},
      {id:12,name:'Vinícius Júnior',pos:'Forward (LW)',img:'https://via.placeholder.com/800x600?text=Vin%C3%ADcius+Jr',goals:95,assists:80,caps:50,bio:'Brazilian winger known for dribbling, pace and exciting runs.'},
      {id:13,name:'N\'Golo Kanté',pos:'Midfielder',img:'https://via.placeholder.com/800x600?text=Ngolo+Kant%C3%A9',goals:30,assists:40,caps:60,bio:'French defensive midfielder, relentless ball-winner and engine.'},
      {id:14,name:'Joshua Kimmich',pos:'Midfielder/Defender',img:'https://via.placeholder.com/800x600?text=Joshua+Kimmich',goals:50,assists:120,caps:85,bio:'Versatile German player, tactical intelligence and passing.'},
      {id:15,name:'Romelu Lukaku',pos:'Forward (ST)',img:'https://via.placeholder.com/800x600?text=Romelu+Lukaku',goals:250,assists:80,caps:95,bio:'Belgian striker powerful and clinical in the box.'}
    ];

    const grid = document.getElementById('playersGrid');
    const modalBackdrop = document.getElementById('modalBackdrop');
    const modalImg = document.getElementById('modalImg');
    const modalName = document.getElementById('modalName');
    const modalShort = document.getElementById('modalShort');
    const modalBio = document.getElementById('modalBio');
    const statGoals = document.getElementById('statGoals');
    const statAssists = document.getElementById('statAssists');
    const statCaps = document.getElementById('statCaps');
    const closeModalBtn = document.getElementById('closeModal');

    function createCard(p){
      const el = document.createElement('article');
      el.className = 'card';
      el.innerHTML = `
        <img class="thumb" src="${p.img}" alt="${p.name}">
        <div class="meta">
          <h3>${p.name}</h3>
          <p>${p.pos}</p>
        </div>
        <button class="btn-foot" aria-label="Open ${p.name} details" data-id="${p.id}">
          <span class="football-emoji">⚽</span>
        </button>
      `;
      const btn = el.querySelector('button');
      btn.addEventListener('click',()=>openModal(p.id));
      return el;
    }

    function openModal(id){
      const p = players.find(x=>x.id===id);
      if(!p) return;
      modalImg.src = p.img;
      modalImg.alt = p.name;
      modalName.textContent = p.name;
      modalShort.textContent = p.pos;
      modalBio.textContent = p.bio;
      statGoals.textContent = p.goals;
      statAssists.textContent = p.assists;
      statCaps.textContent = p.caps;
      modalBackdrop.style.display = 'flex';
      document.body.style.overflow = 'hidden';
    }

    function closeModal(){
      modalBackdrop.style.display = 'none';
      document.body.style.overflow = '';
    }

    // Populate grid
    players.forEach(p=>{
      grid.appendChild(createCard(p));
    });

    // Close handlers
    closeModalBtn.addEventListener('click', closeModal);
    modalBackdrop.addEventListener('click',(e)=>{ if(e.target===modalBackdrop) closeModal(); });
    document.addEventListener('keydown',(e)=>{ if(e.key==='Escape') closeModal(); });
  </script>
</body>
</html>
