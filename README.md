<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CMM VENDAS - Sua rede social</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: #121212;
      color: white;
      scroll-behavior: smooth;
    }

    /* HEADER / BANNER */
    header {
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff0054, #8338ec, #3a86ff);
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    header h1 {
      font-size: 3em;
      margin: 0;
      animation: fadeInDown 1s ease;
    }

    header p {
      font-size: 1.3em;
      margin: 10px 0 0 0;
      animation: fadeIn 2s ease;
    }

    .scroll-down {
      position: absolute;
      bottom: 30px;
      font-size: 2em;
      animation: bounce 2s infinite;
      cursor: pointer;
    }

    @keyframes fadeInDown {
      from { opacity: 0; transform: translateY(-30px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    @keyframes bounce {
      0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
      40% { transform: translateY(-15px); }
      60% { transform: translateY(-7px); }
    }

    /* SEÇÃO REDES SOCIAIS */
    .social {
      padding: 60px 20px;
      background: #1a1a1a;
      text-align: center;
    }

    .social h2 {
      margin-bottom: 30px;
      font-size: 2em;
    }

    .social-buttons {
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }

    .social-buttons a {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 15px 25px;
      font-size: 1.2em;
      font-weight: bold;
      border-radius: 50px;
      text-decoration: none;
      color: white;
      transition: 0.3s ease;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    }

    .social-buttons a:hover {
      transform: scale(1.1);
      box-shadow: 0 6px 15px rgba(0,0,0,0.5);
      filter: brightness(1.2);
    }

    .instagram { background: #E1306C; }
    .tiktok { background: #010101; }
    .youtube { background: #FF0000; }
    .whatsapp { background: #25D366; }

    /* SEÇÃO NOVIDADES */
    .news {
      padding: 60px 20px;
      text-align: center;
      background: #121212;
    }

    .news h2 {
      font-size: 2em;
      margin-bottom: 40px;
    }

    .news-cards {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
    }

    .card {
      background: #1a1a1a;
      padding: 20px;
      border-radius: 15px;
      width: 250px;
      transition: transform 0.3s, box-shadow 0.3s;
    }

    .card:hover {
      transform: translateY(-10px);
      box-shadow: 0 8px 20px rgba(0,0,0,0.6);
    }

    .card h3 { margin-top: 0; }
    .card p { font-size: 0.95em; }

    /* FOOTER */
    footer {
      padding: 20px;
      background: #1a1a1a;
      text-align: center;
      font-size: 0.9em;
    }

    /* RESPONSIVO */
    @media(max-width: 768px){
      header h1 { font-size: 2.2em; }
      header p { font-size: 1.1em; }
      .card { width: 80%; }
    }
  </style>
</head>
<body>

  <!-- BANNER -->
  <header>
    <h1>🌟 CMM VENDAS 🌟</h1>
    <p>Suas redes sociais em um só lugar. Siga, acompanhe e fique por dentro!</p>
    <a href="#social" class="scroll-down"><i class="fas fa-angle-down"></i></a>
  </header>

  <!-- REDES SOCIAIS -->
  <section id="social" class="social">
    <h2>Conecte-se conosco</h2>
    <div class="social-buttons">
      <a href="https://www.instagram.com/cleyssonff_oficial?igsh=MTMwYnRza20wY3FhZA==" target="_blank" class="instagram">
        <i class="fab fa-instagram"></i> Instagram
      </a>
      <a href="https://www.tiktok.com/@cmmgamer01?_t=ZM-8z4D2NA3714&_r=1" target="_blank" class="tiktok">
        <i class="fab fa-tiktok"></i> TikTok
      </a>
      <a href="https://youtube.com/@piseiro01c?si=HuHBaf8J84G3wUwW" target="_blank" class="youtube">
        <i class="fab fa-youtube"></i> YouTube
      </a>
      <a href="https://wa.me/559881066652?text=Olá!%20Quero%20saber%20mais" target="_blank" class="whatsapp">
        <i class="fab fa-whatsapp"></i> WhatsApp
      </a>
    </div>
  </section>

  <!-- NOVIDADES / DESTAQUES -->
  <section class="news">
    <h2>Novidades & Destaques</h2>
    <div class="news-cards">
      <div class="card">
        <h3>Último vídeo no TikTok</h3>
        <p>Confira nossos conteúdos exclusivos e engraçados, sempre com novidades diárias!</p>
      </div>
      <div class="card">
        <h3>Nova publicação no Instagram</h3>
        <p>Posts atualizados com dicas, novidades e conteúdos interativos para você!</p>
      </div>
      <div class="card">
        <h3>Vídeo recente no YouTube</h3>
        <p>Assista aos vídeos mais recentes do nosso canal e não perca nenhum detalhe!</p>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    &copy; 2025 CMM VENDAS | Todos os direitos reservados
  </footer>

</body>
</html>
