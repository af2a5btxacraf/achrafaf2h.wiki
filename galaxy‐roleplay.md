<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Galaxy Roleplay</title>
  <style>
    body { font-family: Arial, sans-serif; background-color: #111; color: white; margin: 0; padding: 0; }
    header { background-color: #222; padding: 20px; text-align: center; }
    h1 { color: #0ff; }
    nav { text-align: center; background-color: #333; padding: 10px; }
    nav a { color: white; margin: 0 15px; text-decoration: none; }
    .content { padding: 20px; }
    .card { background-color: #222; padding: 20px; border-radius: 10px; margin: 20px auto; width: 90%; max-width: 600px; box-shadow: 0 0 10px #0ff; }
    .status { font-weight: bold; color: #0f0; }
  </style>
</head>
<body>
  <header>
    <h1>Galaxy Roleplay</h1>
    <p>IP السيرفر: <strong>31.59.58.52:9992</strong></p>
    <p><a href="https://discord.gg/CXvSEBgqdK" target="_blank" style="color: #0ff;">انضم لديسكورد</a></p>
  </header>

  <nav>
    <a href="#rules">قوانين RP</a>
    <a href="#status">حالة السيرفر</a>
  </nav>

  <div class="content">
    <div id="rules" class="card">
      <h2>قوانين الـ RP</h2>
      <ul>
        <li>ممنوع قتل الناس بدون سبب (RDM)</li>
        <li>ممنوع تخرج عن شخصيتك (FailRP)</li>
        <li>ممنوع السب أو العنصرية</li>
        <li>احترم جميع اللاعبين والإدارة</li>
        <li>ممنوع استخدام الغليتشات أو البرامج المساعدة</li>
      </ul>
    </div>

    <div id="status" class="card">
      <h2>معلومات السيرفر</h2>
      <p>إسم السيرفر: <strong>Galaxy Roleplay</strong></p>
      <p>IP: <strong>31.59.58.52:9992</strong></p>
      <p>الحالة: <span class="status" id="server-status">جاري التحقق...</span></p>
      <p>عدد اللاعبين: <span id="player-count">---</span></p>
    </div>
  </div>

  <script>
    async function fetchServerStatus() {
      try {
        const response = await fetch("https://api.mcstatus.io/v2/status/samp/31.59.58.52:9992");
        const data = await response.json();

        document.getElementById("server-status").textContent = data.online ? "مفتوح" : "مغلق";
        document.getElementById("player-count").textContent = data.players ? data.players.online : "0";
      } catch (e) {
        document.getElementById("server-status").textContent = "غير معروف";
        document.getElementById("player-count").textContent = "0";
      }
    }

    fetchServerStatus();
  </script>
</body>
</html>

