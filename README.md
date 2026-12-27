# THE-LAST-NIGHT
A horror survival game where you collect 3 keys and escape a haunted house while avoiding a monster.

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>THE LAST NIGHT</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#050608;color:white;font-family:Arial;overflow:hidden}
canvas{display:block;width:100vw;height:100vh;touch-action:none}
#start{position:fixed;inset:0;background:#050608;display:flex;align-items:center;justify-content:center;text-align:center}
.panel{padding:25px}
h1{color:#c52b2b;font-size:32px}
button{background:#761c1c;color:white;border:0;border-radius:12px;padding:15px;font-size:18px}
#controls{position:fixed;bottom:15px;left:15px;right:15px;display:flex;justify-content:space-between}
.pad{display:grid;grid-template-columns:55px 55px 55px;gap:4px}
.pad button{width:55px;height:55px;padding:0}
#up{grid-column:2}
#left{grid-column:1}
#down{grid-column:2}
#right{grid-column:3}
#action{width:75px;height:75px;border-radius:50%}
#hud{position:fixed;top:10px;right:10px;left:10px;display:flex;justify-content:space-between}
#msg{position:fixed;top:45%;width:100%;text-align:center}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud"><span id="keys">المفاتيح: 0/3</span><span>THE LAST NIGHT</span></div>
<div id="msg"></div>
<div id="controls">
<div class="pad">
<button id="up">▲</button>
<button id="left">◀</button>
<button id="down">▼</button>
<button id="right">▶</button>
</div>
<button id="action">تفاعل</button>
</div>
<div id="start">
<div class="panel">
<h1>THE LAST NIGHT</h1>
<p>أنت محبوس داخل منزل مهجور.<br>اجمع 3 مفاتيح واهرب قبل أن يمسك بك الوحش!</p>
<button id="begin">ابدأ اللعبة</button>
</div>
</div>
<script>