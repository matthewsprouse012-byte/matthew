<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smooth Scroll Example</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      scroll-behavior: smooth; /* built-in smooth scrolling */
    }
    nav {
      position: fixed;
      top: 0;
      width: 100%;
      background: #222;
      padding: 1rem;
      z-index: 1000;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-size: 1.1rem;
    }
    section {
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2rem;
    }
    #home { background: #3498db; color: white; }
    #about { background: #2ecc71; color: white; }
    #contact { background: #e74c3c; color: white; }
  </style>
</head>
<body>

  <!-- Navigation -->
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>

  <!-- Sections -->
  <section id="home">Welcome to Home</section>
  <section id="about">About Section</section>
  <section id="contact">Contact Section</section>

  <script>
    // Optional JS to enhance smoothness on all browsers
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function (e) {
        e.preventDefault();
        document.querySelector(this.getAttribute('href')).scrollIntoView({
          behavior: 'smooth'
        });
      });
    });
  </script>

</body>
</html>
<button onClick={() => document.getElementById("about").scrollIntoView({ behavior: "smooth" })}>
  Go to About
</button>
