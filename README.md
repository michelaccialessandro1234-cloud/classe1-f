<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Classe 1^F</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background-color: #1e1e1e;
      color: #f0f0f0;
      margin: 0;
      padding: 0;
      height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      transition: background-color 0.6s, color 0.6s;
    }
    h1 {
      font-family: 'Trebuchet MS', cursive;
      font-size: 3em;
      margin-top: 100px;
      text-align: center;
      color: #ffb347;
      text-shadow: 2px 2px 6px rgba(0,0,0,0.5);
      transition: color 0.6s;
    }
    /* Barra di ricerca */
    .search-container {
      position: absolute;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
    }
    .search-box {
      position: relative;
      display: inline-block;
    }
    .search-box input[type="text"] {
      padding: 10px 14px 10px 36px;
      font-size: 1em;
      border: none;
      border-radius: 25px;
      outline: none;
      width: 280px;
      background-color: #2a2a2a;
      color: #fff;
      box-shadow: 0 3px 8px rgba(0,0,0,0.4);
      transition: background-color 0.6s, color 0.6s;
    }
    .search-box::before {
      content: "🔍";
      position: absolute;
      left: 12px;
      top: 50%;
      transform: translateY(-50%);
      font-size: 1em;
      color: #aaa;
    }
    /* Rotella impostazioni */
    .settings-container {
      position: fixed;
      bottom: 20px;
      right: 20px;
    }
    .settings-wheel {
      font-size: 2em;
      cursor: pointer;
      opacity: 0.2;
      transition: opacity 0.3s ease, transform 0.3s ease;
    }
    .settings-container:hover .settings-wheel {
      opacity: 1;
      transform: translateY(-3px) scale(1.05);
    }
    .dropdown {
      position: absolute;
      bottom: 50px;
      right: 0;
      background: #2a2a2a;
      border-radius: 8px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.6);
      display: none;
      flex-direction: column;
      padding: 8px 0;
      animation: fadeSlide 0.6s ease;
      overflow: hidden;
    }
    .dropdown button {
      position: relative;
      background: none;
      border: none;
      color: #f0f0f0;
      font-size: 1em;
      padding: 10px 20px;
      text-align: left;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: transform 0.3s ease, background 0.3s ease;
      overflow: hidden;
      margin: 5px 0;
    }
    .dropdown button:hover {
      background: #444;
      transform: scale(1.05);
    }
    .dropdown button:active {
      transform: scale(0.95);
    }
    /* Effetto ripple limitato */
    .ripple {
      position: absolute;
      border-radius: 50%;
      transform: scale(0);
      animation: ripple 0.6s linear;
      background-color: rgba(255, 255, 255, 0.6);
      pointer-events: none;
      overflow: hidden;
      clip-path: circle(50% at 50% 50%);
    }
    @keyframes ripple { to { transform: scale(4); opacity: 0; } }
    @keyframes fadeSlide { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

    /* Hamburger menu */
    .hamburger { position: absolute; top: 20px; left: 20px; font-size: 2em; cursor: pointer; color: #f0f0f0; }
    .side-menu { position: fixed; top: 0; left: 0; width: 220px; height: 100%; background: #2a2a2a; box-shadow: 2px 0 8px rgba(0,0,0,0.6); display: none; flex-direction: column; padding: 60px 20px; animation-duration: 0.5s; }
    .side-menu button { position: relative; background: none; border: none; color: #f0f0f0; font-size: 1em; padding: 12px 20px; text-align: left; cursor: pointer; display: flex; align-items: center; gap: 8px; transition: transform 0.3s ease, background 0.3s ease; overflow: hidden; margin: 10px 0; border-radius: 8px; font-weight: 500; }
    .side-menu button:hover { background: #444; transform: scale(1.05); }
    .side-menu button:active { transform: scale(0.95); }
    .fade-in { animation: fadeIn 0.5s forwards; }
    .fade-out { animation: fadeOut 0.5s forwards; }
    @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    @keyframes fadeOut { from { opacity: 1; } to { opacity: 0; } }

    /* Icona account */
    .account-icon { position: fixed; top: 20px; right: 20px; width: 45px; height: 45px; border-radius: 50%; background: #2a2a2a; color: #f0f0f0; display: flex; align-items: center; justify-content: center; font-size: 1.5em; cursor: pointer; }
    .account-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.3); display: none; justify-content: center; align-items: center; }
    .account-window { background: #2a2a2a; border-radius: 16px; padding: 20px; width: 350px; display: flex; flex-direction: column; gap: 10px; overflow: hidden; }
    .account-window button { padding: 10px; border-radius: 8px; border: none; cursor: pointer; background: none; color: #f0f0f0; font-size: 1em; transition: transform 0.2s, background 0.3s; overflow: hidden; }
    .account-window button:hover { background: #444; transform: scale(1.05); }
  </style>
</head>
<body>

  <div class="hamburger" onclick="toggleMenu()">☰</div>
  <div class="side-menu" id="sideMenu">
    <button>🆘 Assistenza</button>
    <button>✉️ Contattaci</button>
    <button>👥 Il nostro Team</button>
    <button>🛒 Shop</button>
    <button>⭐ Sponsor</button>
  </div>

  <div class="search-container">
    <div class="search-box">
      <input type="text" placeholder="Cerca...">
    </div>
  </div>

  <h1>Classe 1^F</h1>

  <div class="settings-container">
    <div class="settings-wheel" onclick="toggleDropdown()">⚙️</div>
    <div class="dropdown" id="dropdownMenu">
      <button id="themeToggle">🌗 Cambia tema</button>
    </div>
  </div>

  <div class="account-icon" id="accountIcon">👤</div>
  <div class="account-overlay" id="accountOverlay">
    <div class="account-window">
      <button>👤 Account</button>
      <button>🔒 Privacy e sicurezza</button>
      <button>🧾 Dati personali</button>
      <button>🎨 Personalizzazione</button>
      <button>🚪 Logout</button>
    </div>
  </div>

  <script>
    const dropdown = document.getElementById("dropdownMenu");
    const sideMenu = document.getElementById("sideMenu");
    const accountIcon = document.getElementById("accountIcon");
    const accountOverlay = document.getElementById("accountOverlay");
    const themeToggle = document.getElementById('themeToggle');
    const body = document.body;
    const title = document.querySelector('h1');

    function toggleDropdown() { dropdown.style.display = dropdown.style.display === "flex" ? "none" : "flex"; }

    function toggleMenu() {
      if (sideMenu.style.display === "flex") {
        sideMenu.classList.remove("fade-in");
        sideMenu.classList.add("fade-out");
        setTimeout(() => sideMenu.style.display = "none", 500);
      } else {
        sideMenu.style.display = "flex";
        sideMenu.classList.remove("fade-out");
        sideMenu.classList.add("fade-in");
      }
    }

    accountIcon.addEventListener('click', () => { accountOverlay.style.display = 'flex'; });
    accountOverlay.addEventListener('click', (e) => { if (e.target === accountOverlay) accountOverlay.style.display = 'none'; });

    themeToggle.addEventListener('click', () => {
      if (body.style.backgroundColor === 'white') {
        body.style.backgroundColor = '#1e1e1e';
        body.style.color = '#f0f0f0';
        title.style.color = '#ffb347';
      } else {
        body.style.backgroundColor = 'white';
        body.style.color = 'black';
        title.style.color = '#ff8c00';
      }
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        accountOverlay.style.display = 'none';
        if (sideMenu.style.display === 'flex') toggleMenu();
        dropdown.style.display = 'none';
      }
    });

    function addRippleEffect(buttons) {
      buttons.forEach(button => {
        button.addEventListener('click', function(e) {
          const circle = document.createElement('span');
          circle.classList.add('ripple');
          circle.style.clipPath = 'circle(50% at 50% 50%)';
          const rect = button.getBoundingClientRect();
          circle.style.width = circle.style.height = Math.max(rect.width, rect.height) + 'px';
          circle.style.left = e.clientX - rect.left - (rect.width/2) + 'px';
          circle.style.top = e.clientY - rect.top - (rect.height/2) + 'px';
          button.appendChild(circle);
          setTimeout(() => circle.remove(), 600);
        });
      });
    }

    addRippleEffect(document.querySelectorAll('.side-menu button'));
    addRippleEffect(document.querySelectorAll('.account-window button'));
    addRippleEffect(document.querySelectorAll('#dropdownMenu button'));
  </script>

</body>
</html>
