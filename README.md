<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Budaya Betawi - Artikel Interaktif Panjang</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      background: linear-gradient(#fff8f0, #f5c8c8);
      color: #333;
      scroll-behavior: smooth;
    }

    header {
      background: radial-gradient(circle at top left, #ca3e47, #7b1e28);
      color: white;
      padding: 40px 20px;
      text-align: center;
      box-shadow: 0 5px 10px rgba(0,0,0,0.2);
    }

    header h1 {
      margin: 0;
      font-size: 2.8em;
      text-shadow: 2px 2px 0 #000;
    }

    nav {
      margin-top: 20px;
    }

    nav a {
      color: #ffe68a;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
      font-size: 1.1em;
    }

    section {
      padding: 40px 20px;
      border-bottom: 2px dashed #ca3e47;
      animation: fadeIn 1s ease-in-out;
    }

    section:nth-child(even) {
      background-color: #fff1f1;
    }

    h2 {
      color: #ca3e47;
      margin-bottom: 10px;
      font-size: 2em;
      border-left: 5px solid #ca3e47;
      padding-left: 10px;
    }

    p {
      line-height: 1.8;
      font-size: 1.1em;
      text-align: justify;
    }

    .highlight {
      background-color: #ffe68a;
      padding: 4px 8px;
      border-radius: 4px;
    }

    .toggle-info {
      background-color: #ca3e47;
      color: white;
      padding: 8px 12px;
      border: none;
      border-radius: 5px;
      margin-top: 10px;
      cursor: pointer;
    }

    .hidden {
      display: none;
      margin-top: 10px;
    }

    .gallery {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
      justify-content: center;
      margin-top: 20px;
    }

    .gallery img {
      width: 280px;
      height: auto;
      border-radius: 15px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
      transition: transform 0.3s ease;
    }

    .gallery img:hover {
      transform: scale(1.05);
    }

    footer {
      background-color: #ca3e47;
      color: white;
      text-align: center;
      padding: 20px;
      font-weight: bold;
    }

    #topBtn {
      position: fixed;
      bottom: 30px;
      right: 30px;
      background-color: #ca3e47;
      color: white;
      border: none;
      border-radius: 50%;
      width: 50px;
      height: 50px;
      font-size: 1.5em;
      cursor: pointer;
      box-shadow: 0 4px 6px rgba(0,0,0,0.3);
      display: none;
      z-index: 1000;
    }

    @keyframes fadeIn {
      from {opacity: 0; transform: translateY(20px);}
      to {opacity: 1; transform: translateY(0);}
    }
  </style>
</head>
<body>

<header>
  <h1>✨ Budaya Betawi ✨</h1>
  <nav>
    <a href="#sejarah">Sejarah</a>
    <a href="#adat">Adat</a>
    <a href="#kesenian">Kesenian</a>
    <a href="#kuliner">Kuliner</a>
  </nav>
</header>

<main>

  <section id="sejarah">
    <h2>Sejarah Suku Betawi</h2>
    <p>
      Suku Betawi merupakan kelompok etnis asli yang mendiami wilayah Jakarta dan sekitarnya. Mereka terbentuk sebagai hasil dari <span class="highlight">percampuran budaya</span> yang terjadi selama masa kolonial Belanda, ketika Batavia menjadi pusat perdagangan internasional.
    </p>
    <p>
      Sejarah mencatat bahwa orang Betawi berasal dari perpaduan suku Jawa, Sunda, Bali, Bugis, Ambon, Makassar, Tionghoa, Arab, India, dan Eropa. Karena itu, budaya Betawi menjadi sangat kaya dan unik.
    </p>
    <button class="toggle-info" onclick="toggleInfo('info1')">Baca Selengkapnya</button>
    <p id="info1" class="hidden">
      Bahasa Betawi sendiri banyak dipengaruhi oleh Bahasa Melayu, Arab, hingga Hokkien Tionghoa. Pada masa kolonial, pemerintah Belanda memindahkan berbagai suku ke Batavia untuk bekerja, dan dari sinilah terbentuknya komunitas Betawi yang memiliki karakteristik berbeda dari suku lain di Indonesia.
    </p>
  </section>

  <section id="adat">
    <h2>Adat & Tradisi Betawi</h2>
    <p>
      Betawi memiliki adat istiadat yang sangat lekat dengan kehidupan sehari-hari, terutama dalam hal pernikahan, sunatan, dan upacara keagamaan. <span class="highlight">Tradisi Palang Pintu</span> menjadi ciri khas utama dalam adat pernikahan Betawi.
    </p>
    <p>
      Selain itu, dalam acara keluarga, seperti akikah atau selamatan, masyarakat Betawi selalu mengedepankan prinsip gotong royong. Pantun juga menjadi bagian tak terpisahkan dalam percakapan mereka, sebagai bentuk hiburan dan kesopanan.
    </p>
    <div class="gallery">
      <img src="assets/palang-pintu.jpg" alt="Tradisi Palang Pintu">
      <img src="assets/adat-betawi.jpg" alt="Adat Betawi">
    </div>
  </section>

  <section id="kesenian">
    <h2>Kesenian Betawi</h2>
    <p>
      Budaya Betawi sangat kaya dalam seni pertunjukan. Mulai dari teater tradisional hingga musik dan tarian. Berikut beberapa bentuk kesenian populer:
    </p>
    <ul>
      <li><strong>Ondel-Ondel:</strong> Boneka besar setinggi 2-3 meter yang digunakan dalam arak-arakan budaya.</li>
      <li><strong>Lenong:</strong> Teater rakyat yang penuh komedi dan kritik sosial.</li>
      <li><strong>Gambang Kromong:</strong> Musik campuran Tionghoa dan Betawi dengan alat gambang dan kromong.</li>
      <li><strong>Tari Topeng Betawi:</strong> Tarian dengan penggunaan topeng yang melambangkan watak manusia.</li>
    </ul>
    <div class="gallery">
      <img src="assets/ondel.jpg" alt="Ondel-Ondel">
      <img src="assets/gambang-kromong.jpg" alt="Gambang Kromong">
      <img src="assets/tari-topeng.jpg" alt="Tari Topeng Betawi">
    </div>
  </section>

  <section id="kuliner">
    <h2>Kuliner Khas Betawi</h2>
    <p>
      Kuliner Betawi terkenal dengan cita rasa gurih dan penggunaan santan serta rempah yang kaya. Makanan khas yang paling terkenal antara lain:
    </p>
    <ul>
      <li><strong>Soto Betawi:</strong> Kuah santan dan daging sapi yang lembut menjadi sajian favorit.</li>
      <li><strong>Kerak Telor:</strong> Makanan yang sering dijual saat festival, berbahan dasar telur bebek dan ketan.</li>
      <li><strong>Sayur Babanci:</strong> Masakan unik dengan lebih dari 20 jenis rempah dan tidak menggunakan daging.</li>
      <li><strong>Semur Jengkol:</strong> Makanan khas penuh aroma dan sangat populer di kalangan orang Betawi.</li>
    </ul>
    <div class="gallery">
      <img src="assets/soto-betawi.jpg" alt="Soto Betawi">
      <img src="assets/kerak-telor.jpg" alt="Kerak Telor">
      <img src="assets/semur-jengkol.jpg" alt="Semur Jengkol">
    </div>
  </section>

</main>

<footer>
  &copy; 2025 Budaya Betawi | Website oleh Nalend
</footer>

<!-- Tombol kembali ke atas -->
<button id="topBtn" onclick="scrollToTop()">↑</button>

<script>
  function toggleInfo(id) {
    document.getElementById(id).classList.toggle('hidden');
  }

  // Tombol kembali ke atas
  window.onscroll = function () {
    const btn = document.getElementById("topBtn");
    if (document.body.scrollTop > 200 || document.documentElement.scrollTop > 200) {
      btn.style.display = "block";
    } else {
      btn.style.display = "none";
    }
  };

  function scrollToTop() {
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
</script>

</body>
</html>
