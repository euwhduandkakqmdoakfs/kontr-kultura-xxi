<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Контр-культура XXI</title>

  <!-- Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: #0b0b0b;
      color: #eaeaea;
      line-height: 1.6;
      overflow-x: hidden;
    }

    a {
      color: #eaeaea;
      text-decoration: none;
    }

    /* Background character */
    .bg-character {
      position: fixed;
      inset: 0;
      background: url("character.jpg") center center no-repeat;
      background-size: contain;
      opacity: 0.15;
      animation: breathe 8s ease-in-out infinite;
      pointer-events: none;
      z-index: 0;
    }

    @keyframes breathe {
      0% { transform: scale(1) translateY(0); opacity: 0.13; }
      50% { transform: scale(1.03) translateY(-6px); opacity: 0.18; }
      100% { transform: scale(1) translateY(0); opacity: 0.13; }
    }

    /* Layout */
    .container {
      position: relative;
      z-index: 1;
      max-width: 900px;
      margin: 0 auto;
      padding: 80px 20px;
    }

    section {
      margin-bottom: 80px;
    }

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 48px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 20px;
    }

    h2 {
      font-family: 'Playfair Display', serif;
      font-size: 28px;
      margin-bottom: 20px;
    }

    p {
      max-width: 700px;
      margin-bottom: 15px;
      color: #cfcfcf;
    }

    .buttons {
      margin-top: 30px;
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
    }

    .btn {
      padding: 12px 22px;
      border: 1px solid #444;
      transition: 0.3s ease;
      font-size: 14px;
      letter-spacing: 0.05em;
      text-transform: uppercase;
    }

    .btn:hover {
      background: #eaeaea;
      color: #0b0b0b;
    }

    .price-block {
      margin-bottom: 30px;
    }

    .item {
      margin-bottom: 14px;
    }

    .item strong {
      color: #eaeaea;
      font-weight: 500;
    }

    .item span {
      color: #9a9a9a;
      font-size: 14px;
      display: block;
    }

    footer {
      border-top: 1px solid #222;
      padding-top: 30px;
      font-size: 14px;
      color: #888;
    }

    @media (max-width: 600px) {
      h1 { font-size: 34px; }
      h2 { font-size: 22px; }
    }
  </style>
</head>
<body>

  <!-- Background -->
  <div class="bg-character"></div>

  <div class="container">

    <!-- HERO -->
    <section>
      <h1>Контр-культура XXI</h1>
      <p>Независимый архив идей, расследований и практик. Не для всех.</p>

      <div class="buttons">
        <a class="btn" href="https://t.me/+z5eo2xAXWGQ2NzE6" target="_blank">Telegram-канал</a>
        <a class="btn" href="https://t.me/tochkaosint" target="_blank">Связаться</a>
        <a class="btn" href="https://t.me/+QQLSu1Selw05ODhi" target="_blank">Чат</a>
      </div>
    </section>

    <!-- PAYMENT -->
    <section>
      <h2>Способ оплаты</h2>
      <p>USDT (TRC20), TON</p>
      <p>При необходимости — помощь с созданием и пополнением криптокошелька.</p>
    </section>

    <!-- INVESTIGATIONS -->
    <section>
      <h2>Расследования</h2>
      <div class="price-block">
        <div class="item"><strong>Информационное досье — 4.99 USDT</strong><span>Сбор данных.</span></div>
        <div class="item"><strong>Оперативное досье — 8.99 USDT+</strong><span>Сбор и анализ данных.</span></div>
        <div class="item"><strong>Разведывательное досье — 8.99 USDT+</strong><span>Сбор, анализ и разведка.</span></div>
      </div>
      <a class="btn" href="https://t.me/tochkaosint" target="_blank">Связаться для доступа</a>
    </section>
<!-- EDUCATION -->
    <section>
      <h2>Обучение</h2>
      <div class="price-block">
        <div class="item"><strong>Наставничество — 29.99 USDT / месяц</strong><span>OSINT, анализ данных, GEOINT, HUMINT, социальная инженерия и смежные направления.</span></div>
        <div class="item"><strong>Личный Архив — 5.99 USDT / навсегда</strong><span>Приватный форум, инструменты, методички, практика и комьюнити.</span></div>
      </div>
      <a class="btn" href="https://t.me/tochkaosint" target="_blank">Запросить доступ</a>
    </section>

    <!-- ADS -->
    <section>
      <h2>Реклама</h2>
      <div class="price-block">
        <div class="item"><strong>Telegram-канал 1/24 — 8.99 USDT</strong></div>
        <div class="item"><strong>Telegram-канал 1/24 (выходные) — 6.99 USDT</strong></div>
      </div>
    </section>

    <!-- LEISURE -->
    <section>
      <h2>Досуг</h2>
      <div class="price-block">
        <div class="item"><strong>Префикс в чате — 1.99 USDT</strong></div>
        <div class="item"><strong>Префикс в чате (администратор) — 10.99 USDT</strong></div>
        <div class="item"><strong>Префикс в Личном Архиве — 5.99 USDT</strong></div>
        <div class="item"><strong>Префикс в Личном Архиве (администратор) — 15.99 USDT</strong></div>
        <span>Префикс — плашка над никнеймом в выбранной группе проекта.</span>
      </div>
    </section>

    <!-- FOOTER -->
    <footer>
      <p>Связь и доступ: <a href="https://t.me/tochkaosint" target="_blank">@tochkaosint</a></p>
      <p>Контр-культура XXI · XXI век без иллюзий</p>
    </footer>

  </div>
</body>
</html>
