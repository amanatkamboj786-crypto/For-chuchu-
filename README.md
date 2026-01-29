<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For My Chuchu ❤️</title>

  <style>
    body {
      background: #ffe6ee;
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 40px;
      overflow: hidden;
    }

    .card {
      background: white;
      padding: 25px;
      border-radius: 20px;
      max-width: 360px;
      margin: auto;
      box-shadow: 0 10px 20px rgba(0,0,0,0.15);
      position: relative;
      z-index: 2;
    }

    h1 {
      color: #ff4d6d;
    }

    p {
      font-size: 18px;
      color: #333;
    }

    button {
      background: #ff4d6d;
      color: white;
      border: none;
      padding: 12px 20px;
      border-radius: 25px;
      font-size: 16px;
      cursor: pointer;
      margin: 10px;
    }

    button:hover {
      background: #ff1f4d;
    }

    .yes {
      background: #ff4d6d;
    }

    .no {
      background: #999;
    }

    #msg {
      margin-top: 20px;
      font-size: 20px;
      color: #ff4d6d;
      display: none;
    }

    .kiss {
      position: absolute;
      font-size: 24px;
      animation: fly 4s linear infinite;
      opacity: 0.8;
    }

    @keyframes fly {
      0% {
        transform: translateY(100vh) scale(0.8);
        opacity: 0;
      }
      50% {
        opacity: 1;
      }
      100% {
        transform: translateY(-10vh) scale(1.2);
        opacity: 0;
      }
    }
  </style>
</head>

<body>

  <!-- Flying kisses -->
  <div class="kiss" style="left:10%; animation-delay:0s;">💋</div>
  <div class="kiss" style="left:30%; animation-delay:1s;">😘</div>
  <div class="kiss" style="left:50%; animation-delay:2s;">💋</div>
  <div class="kiss" style="left:70%; animation-delay:1.5s;">😘</div>
  <div class="kiss" style="left:90%; animation-delay:0.5s;">💋</div>

  <div class="card">
    <h1>Hey Chuchu 🥺❤️</h1>
    <p>Mujhse thodi si galti ho gayi…</p>
    <p>Par tum ho meri duniya 😘</p>

    <button onclick="showLove()">Tap here baby 💕</button>

    <div id="msg"></div>

    <p style="margin-top:25px;">Will you forgive your bchaaa? 🥺</p>

    <button class="yes" onclick="forgive()">Yes 💖</button>
    <button class="no" onclick="notForgive()">No 😤</button>
  </div>

  <script>
    const messages = [
      "Chuchu 😘❤️ I love you the most",
      "Mera bchaaa 🥺 please maan jao na",
      "Tum ho toh sab theek lagta hai 🫶",
      "Your smile is my peace baby 😍",
      "I’m really really sorry jaan 😔❤️",
      "Only yours, always 💕"
    ];

    function showLove() {
      const msg = document.getElementById("msg");
      msg.style.display = "block";
      msg.innerText = messages[Math.floor(Math.random() * messages.length)];
    }

    function forgive() {
      alert("Yayyy 🥹💖 Chuchu maan gyaaaa! Flying kisses only for you 😘💋");
    }

    function notForgive() {
      alert("Aww 😔 bchaaa will try harder 🥺❤️ please naaa");
    }
  </script>

</body>
</html>
