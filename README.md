<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Agar.io Clone Modular</title>
  <style>
    html, body { margin:0; padding:0; overflow:hidden; background:#111; touch-action:none; }
    canvas { display:block; background:#1e1e1e; }
    #ui { position:fixed; top:10px; left:10px; color:#fff; font-family:Arial; font-size:14px; }
    #leaderboard { position:fixed; top:10px; right:10px; color:#fff; font-family:Arial; font-size:14px; background:rgba(0,0,0,0.4); padding:8px; border-radius:6px; }
    #minimap { position:fixed; bottom:10px; right:10px; width:150px; height:150px; background:#000; border:2px solid #555; }
  </style>
</head>
<body>
  <div id="ui"></div>
  <div id="leaderboard"></div>
  <canvas id="game"></canvas>
  <canvas id="minimap"></canvas>

  <script type="module" src="src/main.js"></script>
</body>
</html>
