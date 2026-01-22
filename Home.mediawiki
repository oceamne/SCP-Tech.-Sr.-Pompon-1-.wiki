<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>SCP Foundation – Archives Sécurisées</title>
  <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      background: linear-gradient(#3a2508, #140a02);
      font-family: 'Press Start 2P', monospace;
      color: #f4d000;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background: repeating-linear-gradient(
        rgba(255,255,255,0.03),
        rgba(255,255,255,0.03) 1px,
        transparent 1px,
        transparent 2px
      );
      pointer-events: none;
    }

    header {
      text-align: center;
      padding: 40px 20px;
    }

    header img {
      width: 180px;
      image-rendering: pixelated;
    }

    h1 { letter-spacing: 4px; }

    .container {
      max-width: 1000px;
      margin: auto;
      padding: 20px;
      display: flex;
      gap: 30px;
    }

    .scp-list {
      width: 35%;
      border: 2px solid #f4d000;
      padding: 20px;
      background: #120900;
    }

    .scp-list input,
    .scp-list select {
      width: 100%;
      margin-bottom: 15px;
      padding: 8px;
      background: black;
      border: 1px solid #f4d000;
      color: #f4d000;
      font-family: inherit;
      font-size: 10px;
    }

    .scp-item {
      cursor: pointer;
      padding: 10px;
      border-bottom: 1px solid #f4d00055;
    }

    .scp-item:hover {
      background: #f4d000;
      color: #120900;
    }

    .scp-detail {
      width: 65%;
      border: 2px solid #f4d000;
      padding: 20px;
      background: #120900;
      min-height: 300px;
      animation: flicker 2s infinite;
    }

    .photo-btn {
      margin: 20px 0;
      padding: 10px;
      background: none;
      border: 2px solid #f4d000;
      color: #f4d000;
      font-family: inherit;
      cursor: pointer;
    }

    .photo-btn:hover {
      background: #f4d000;
      color: #120900;
    }

    .scp-photo {
      display: none;
      margin-top: 20px;
      max-width: 100%;
      border: 2px solid #f4d000;
    }
    }

    @keyframes flicker {
      0% { opacity: 1; }
      50% { opacity: 0.96; }
      100% { opacity: 1; }
    }

    .safe { color: lime; }
    .euclid { color: orange; }
    .keter { color: red; }
  </style>
</head>
<body>

<header>
  <img src="scp-logo.png" alt="SCP Logo">
  <h1>SCP FOUNDATION</h1>
  <p>Archives sécurisées – Niveau 3</p>
</header>

<div class="container">
  <div class="scp-list">
    <h2>LISTE SCP</h2>
    <input type="text" id="search" placeholder="RECHERCHE SCP" onkeyup="filterSCP()">
    <select id="classFilter" onchange="filterSCP()">
      <option value="">TOUTES CLASSES</option>
      <option value="safe">SAFE</option>
      <option value="euclid">EUCLID</option>
      <option value="keter">KETER</option>
    </select>

    <div class="scp-item" data-class="euclid" onclick="loadSCP(173)">SCP-173</div>
    <div class="scp-item" data-class="euclid" onclick="loadSCP(96)">SCP-096</div>
    <div class="scp-item" data-class="euclid" onclick="loadSCP(3008)">SCP-3008</div>
  </div>

  <div class="scp-detail" id="detail">
    <p>> Sélectionnez un SCP pour afficher le dossier.</p>
  </div>
</div>

<div id="loader" style="display:none; padding:20px; border:2px solid #f4d000; background:#120900; margin:20px auto; max-width:600px;">
  <p id="loadingText">LOADING DATA</p>
  <div style="width:100%; height:10px; border:1px solid #f4d000;">
    <div id="bar" style="height:100%; width:0%; background:#f4d000;"></div>
  </div>
</div>

<audio id="keySound" src="key.mp3" preload="auto"></audio>

<script>
  const scpData = {
    173: {
      title: "SCP-173",
      class: "euclid",
      desc: "Statue en béton armé animée. Ne jamais rompre le contact visuel.",
      procedures: "Confiné dans une cellule sécurisée. Accès limité à 3 personnes.",
      image: "scp-173.jpg"
    },
    96: {
      title: "SCP-096",
      class: "euclid",
      desc: "Humanoïde extrêmement hostile lorsqu'observé.",
      procedures: "Aucun contact visuel autorisé.",
      image: "scp-096.jpg"
    },
    3008: {
      title: "SCP-3008",
      class: "euclid",
      desc: "Dimension anormale ressemblant à un magasin IKEA infini.",
      procedures: "Exploration limitée. Personnel MTF requis.",
      image: "scp-3008.jpg"
    }
  };

  function filterSCP() {
    const q = document.getElementById('search').value.toLowerCase();
    const cls = document.getElementById('classFilter').value;

    document.querySelectorAll('.scp-item').forEach(item => {
      const matchText = item.textContent.toLowerCase().includes(q);
      const matchClass = !cls || item.dataset.class === cls;
      item.style.display = (matchText && matchClass) ? 'block' : 'none';
    });
  }

  function typeText(element, text, speed = 20) {
    element.innerHTML = '';
    let i = 0;
    const sound = document.getElementById('keySound');

    const interval = setInterval(() => {
      element.innerHTML += text.charAt(i);
      sound.currentTime = 0;
      sound.play().catch(() => {});
      i++;
      if (i >= text.length) clearInterval(interval);
    }, speed);
  }

  function togglePhoto() {
    const img = document.getElementById('scpPhoto');
    img.style.display = img.style.display === 'block' ? 'none' : 'block';
  }

  function loadSCP(id) {
    const scp = scpData[id];
    const detail = document.getElementById('detail');
    const loader = document.getElementById('loader');
    const bar = document.getElementById('bar');
    const loadingText = document.getElementById('loadingText');

    detail.innerHTML = '';
    loader.style.display = 'block';
    bar.style.width = '0%';

    let progress = 0;
    const loadingInterval = setInterval(() => {
      progress += 10;
      bar.style.width = progress + '%';
      loadingText.textContent = 'LOADING DATA' + '.'.repeat((progress / 10) % 4);

      if (progress >= 100) {
        clearInterval(loadingInterval);
        loader.style.display = 'none';

        detail.innerHTML = `
          <h2 id="t"></h2>
          <p>Classe : <span class="${scp.class}">${scp.class.toUpperCase()}</span></p>
          <button class="photo-btn" onclick="togglePhoto()">AFFICHER LA PHOTO</button>
          <img id="scpPhoto" class="scp-photo" src="${scp.image}" alt="Image SCP">
          <h3>Description</h3>
          <p id="d"></p>
          <h3>Procédures de Confinement</h3>
          <p id="p"></p>
        `;

        typeText(document.getElementById('t'), scp.title);
        setTimeout(() => typeText(document.getElementById('d'), scp.desc), 400);
        setTimeout(() => typeText(document.getElementById('p'), scp.procedures), 800);
      }
    }, 120);
  }
</script>

</body>
</html>
