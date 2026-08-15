<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday,della she's My Love 🖤</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Segoe UI", sans-serif;
    }

    body {
      min-height: 100vh;
      background:
        radial-gradient(circle at top, #3b1018 0%, #12070a 35%, #050505 75%);
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
    }

    /* Background glow */
    body::before {
      content: "";
      position: fixed;
      width: 350px;
      height: 350px;
      background: #7a1024;
      filter: blur(150px);
      opacity: .25;
      top: -100px;
      left: -100px;
    }

    body::after {
      content: "";
      position: fixed;
      width: 300px;
      height: 300px;
      background: #b00030;
      filter: blur(150px);
      opacity: .18;
      bottom: -100px;
      right: -100px;
    }

    .container {
      width: 90%;
      max-width: 700px;
      padding: 45px 30px;
      text-align: center;
      border: 1px solid rgba(255, 255, 255, .12);
      border-radius: 25px;
      background: rgba(10, 5, 7, .75);
      backdrop-filter: blur(15px);
      box-shadow:
        0 0 50px rgba(120, 0, 30, .25),
        inset 0 0 30px rgba(255, 255, 255, .02);
      z-index: 2;
    }

    .small {
      color: #d9a3ac;
      letter-spacing: 5px;
      font-size: 12px;
      text-transform: uppercase;
      margin-bottom: 15px;
    }

    h1 {
      font-size: clamp(40px, 9vw, 75px);
      font-weight: 300;
      letter-spacing: 3px;
      text-shadow: 0 0 25px rgba(255, 50, 90, .5);
    }

    h1 span {
      color: #d71945;
    }

    .heart {
      font-size: 45px;
      margin: 15px 0;
      animation: heartbeat 1.5s infinite;
      filter: drop-shadow(0 0 15px #d71945);
    }

    @keyframes heartbeat {
      0%, 100% {
        transform: scale(1);
      }
      50% {
        transform: scale(1.25);
      }
    }

    .message {
      margin: 20px auto;
      max-width: 550px;
      min-height: 100px;
      color: #ddd;
      font-size: 16px;
      line-height: 1.8;
    }

    .cursor {
      color: #d71945;
      animation: blink .7s infinite;
    }

    @keyframes blink {
      50% {
        opacity: 0;
      }
    }

    button {
      margin-top: 20px;
      padding: 14px 28px;
      border: 1px solid #8f1632;
      border-radius: 50px;
      background: rgba(120, 10, 35, .2);
      color: white;
      cursor: pointer;
      font-size: 14px;
      letter-spacing: 1px;
      transition: .3s;
      box-shadow: 0 0 20px rgba(160, 0, 40, .15);
    }

    button:hover {
      background: #8f1632;
      box-shadow: 0 0 30px rgba(215, 25, 69, .5);
      transform: translateY(-3px);
    }

    .surprise {
      display: none;
      margin-top: 30px;
      padding: 25px;
      border-top: 1px solid rgba(255,255,255,.1);
      animation: fadeIn 1.5s ease;
    }

    .surprise h2 {
      color: #e02a51;
      font-weight: 400;
      margin-bottom: 15px;
    }

    .surprise p {
      color: #ccc;
      line-height: 1.8;
      font-size: 15px;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(15px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Floating hearts */
    .floating-heart {
      position: fixed;
      bottom: -30px;
      color: #a91435;
      font-size: 18px;
      pointer-events: none;
      animation: floatUp linear forwards;
      opacity: .7;
    }

    @keyframes floatUp {
      from {
        transform: translateY(0) rotate(0deg);
        opacity: 0;
      }
      20% {
        opacity: .8;
      }
      to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
      }
    }

    .footer {
      margin-top: 25px;
      font-size: 11px;
      color: #777;
      letter-spacing: 2px;
    }
  </style>
</head>

<body>

  <div class="container">

    <div class="small">For The One I Love</div>

    <h1>
      Happy <span>Birthday</span>
    </h1>

    <div class="heart">♥</div>

    <div class="message">
      <span id="typing"></span><span class="cursor">|</span>
    </div>

    <button onclick="showSurprise()">
      Buka Kejutan ❤️
    </button>

    <div class="surprise" id="surprise">

      <h2>Untuk Kamu, Sayang 🖤</h2>

      <p>
        Selamat ulang tahun untuk seseorang yang berhasil membuat
        hari-hariku terasa lebih berarti.
        <br><br>

        Aku mungkin nggak selalu pandai menunjukkan semuanya,
        tapi satu hal yang pasti...
        aku bersyukur pernah menemukan kamu.
        <br><br>

        Semoga di umur kamu yang baru,
        lebih banyak hal baik datang menghampiri.
        Jangan takut dengan masa depan,
        karena selama aku masih di sampingmu,
        kita hadapi semuanya bersama.
        <br><br>

        <b>Happy Birthday, my love.</b><br>
        I hope I can keep celebrating your birthdays
        with you for many years to come. ❤️
      </p>

    </div>

    <div class="footer">
      MADE WITH LOVE • JUST FOR YOU
    </div>

  </div>

  <script>

    /* =========================
       TEKS UCAPAN
    ========================= */

    const text =
      "Hari ini bukan cuma tentang bertambahnya usia kamu... " +
      "tapi tentang betapa beruntungnya dunia karena seseorang seperti kamu pernah lahir. " +
      "Semoga senyum kamu selalu punya alasan untuk tetap tinggal.";

    let index = 0;

      function typingEffect() {
      if (index < text.length) {
        document.getElementById("typing").textContent += text.charAt(index);
        index++;
        setTimeout(typingEffect, 45);
      }
    }

    typingEffect();


    /* =========================
       TOMBOL KEJUTAN
    ========================= */

    function showSurprise() {

      const surprise = document.getElementById("surprise");

      surprise.style.display = "block";

      for (let i = 0; i < 25; i++) {
        createHeart();
      }
    }


    /* =========================
       FLOATING HEART
    ========================= */

    function createHeart() {

      const heart = document.createElement("div");

      heart.classList.add("floating-heart");

      heart.innerHTML = Math.random() > .5 ? "♥" : "♡";

      heart.style.left = Math.random() * 100 + "vw";

      heart.style.fontSize =
        (Math.random() * 20 + 10) + "px";

      heart.style.animationDuration =
        (Math.random() * 5 + 5) + "s";

      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 10000);
    }

    setInterval(createHeart, 1000);

  </script>

</body>
</html>
