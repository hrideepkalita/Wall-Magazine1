# Wall-Magazine1<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BCA Wall Magazine - Digital Culture</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f4f4;
      color: #333;
      line-height: 1.6;
    }
    header, footer {
      background-color: #0056b3;
      color: white;
      text-align: center;
      padding: 1em 0;
    }
    nav {
      background-color: #333;
      text-align: center;
      padding: 0.5em 0;
    }
    nav ul {
      list-style: none;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
    }
    nav ul li {
      margin: 0 15px;
    }
    nav ul li a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }
    nav ul li a:hover {
      color: #ffd700;
    }
    main {
      padding: 2em;
      max-width: 900px;
      margin: auto;
    }
    section {
      background: white;
      padding: 2em;
      margin-bottom: 2em;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      position: relative;
    }
    section::after {
      content: "BCA";
      position: absolute;
      bottom: 20px;
      right: 20px;
      font-size: 2.5em;
      color: rgba(180, 180, 180, 0.15);
      transform: rotate(-20deg);
      pointer-events: none;
    }
    .slideshow-container {
      max-width: 1000px;
      position: relative;
      margin: auto;
    }
    .mySlides {
      display: none;
    }
    .mySlides img {
      width: 100%;
      height: auto;
      border-radius: 8px;
    }
    img {
      max-width: 100%;
      height: auto;
      border-radius: 8px;
      margin-bottom: 1em;
    }
    footer a {
      color: #fff;
    }
    .fade {
      animation: fade 1.5s ease-in-out;
    }
    @keyframes fade {
      from {opacity: 0.4}
      to {opacity: 1}
    }
  </style>
</head>
<body>

  <header>
    <h1>BCA WALL MAGAZINE</h1>
    <p>A BCA First Semester Project on Digital Culture</p>
  </header>

  <nav>
    <ul>
      <li><a href="#definition">Definition</a></li>
      <li><a href="#impact">Impact</a></li>
      <li><a href="#creativity">Creativity</a></li>
      <li><a href="#ai">Future of AI</a></li>
      <li><a href="#article">AI & ML</a></li>
    </ul>
  </nav>

  <main>
    <!-- Slideshow -->
    <section id="hero">
      <div class="slideshow-container">
        <div class="mySlides fade"><img src="https://source.unsplash.com/1200x600/?digital,technology" alt="Digital Culture"></div>
        <div class="mySlides fade"><img src="https://source.unsplash.com/1200x600/?internet,socialmedia" alt="Social Media"></div>
        <div class="mySlides fade"><img src="https://source.unsplash.com/1200x600/?digital,art" alt="Digital Creativity"></div>
        <div class="mySlides fade"><img src="https://source.unsplash.com/1200x600/?artificial,intelligence" alt="Artificial Intelligence"></div>
        <div class="mySlides fade"><img src="https://source.unsplash.com/1200x600/?machinelearning,ai" alt="Machine Learning"></div>
      </div>
    </section>

    <!-- Sections -->
    <section id="definition">
      <h2>What is Digital Culture?</h2>
      <img src="https://source.unsplash.com/800x400/?technology,culture" alt="Digital Culture">
      <p>Digital culture refers to the social and cultural changes brought about by digital technology. It shapes how we interact, learn, work, and create in today’s world.</p>
    </section>

    <section id="impact">
      <h2>Impact on Society</h2>
      <img src="https://source.unsplash.com/800x400/?society,technology" alt="Impact on Society">
      <p>Digital culture has democratized knowledge and enabled global collaboration. Yet, it also raises issues like privacy, misinformation, and digital addiction.</p>
    </section>

    <section id="creativity">
      <h2>Digital Creativity</h2>
      <img src="https://source.unsplash.com/800x400/?digital,creativity" alt="Digital Creativity">
      <p>Artists now use digital tools like design software, DAWs, and 3D modeling to reach global audiences instantly, opening new creative possibilities.</p>
    </section>

    <section id="ai">
      <h2>The Future of AI</h2>
      <img src="https://source.unsplash.com/800x400/?future,ai" alt="Future of AI">
      <p>Artificial Intelligence is transforming healthcare, climate research, and education. Its evolution will redefine the collaboration between humans and machines.</p>
    </section>

    <section id="article">
      <h2>AI and Machine Learning</h2>
      <img src="https://source.unsplash.com/800x400/?ai,machinelearning" alt="AI & ML">
      <p>AI is the science of creating systems that mimic human intelligence. Machine Learning, a subset of AI, enables systems to learn from data and improve without explicit programming.</p>
    </section>
  </main>

  <footer>
    <p>Project by: Your Name(s) | BCA First Semester</p>
    <p>Contact: <a href="mailto:youremail@example.com">youremail@example.com</a></p>
  </footer>

  <script>
    let slideIndex = 0;
    showSlides();
    function showSlides() {
      let slides = document.getElementsByClassName("mySlides");
      for (let i = 0; i < slides.length; i++) {
        slides[i].style.display = "none";
      }
      slideIndex++;
      if (slideIndex > slides.length) { slideIndex = 1 }
      slides[slideIndex-1].style.display = "block";
      setTimeout(showSlides, 4000);
    }
  </script>

</body>
</html>
