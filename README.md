# Patricia-Andrea-Salvador
My Portfolio
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Your Name | Professional Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
  /* RESET & BASE */
  * { margin:0; padding:0; box-sizing:border-box; scroll-behavior:smooth; }
  body { font-family: 'Roboto', sans-serif; line-height:1.6; color:#333; background:#f9f9f9; transition: background 0.3s, color 0.3s; }

  /* DARK MODE */
  body.dark { background:#111; color:#eee; }
  body.dark header, body.dark footer { background:#000; color:#eee; }
  body.dark nav a { color:#aaa; }
  body.dark nav a:hover { color:#38bdf8; }

  /* HEADER */
  header { background:#0f172a; color:#fff; padding:3rem 2rem; text-align:center; position:sticky; top:0; z-index:1000; }
  header h1 { font-size:2.8rem; font-weight:700; }
  header p { margin-top:0.5rem; font-size:1.2rem; color:#cbd5e1; }
  nav { margin-top:1rem; }
  nav a { margin:0 1rem; font-weight:500; color:#cbd5e1; transition:0.3s; }
  nav a:hover { color:#38bdf8; }

  /* LIGHT/DARK TOGGLE BUTTON */
  .toggle-btn { position:absolute; top:1rem; right:1rem; background:#38bdf8; border:none; padding:0.5rem 1rem; border-radius:5px; color:#fff; cursor:pointer; font-weight:500; transition:0.3s; }
  .toggle-btn:hover { background:#0ea5e9; }

  /* SECTIONS */
  section { padding:4rem 2rem; max-width:1000px; margin:auto; }
  section h2 { text-align:center; font-size:2rem; margin-bottom:2rem; color:#0f172a; }
  body.dark section h2 { color:#fff; }

  /* ABOUT */
  .about p { text-align:center; max-width:700px; margin:auto; font-size:1.1rem; color:#475569; }
  body.dark .about p { color:#ccc; }

  /* SKILLS */
  .skills { display:flex; flex-wrap:wrap; justify-content:center; gap:1.5rem; margin-top:2rem; }
  .skill { background:#fff; padding:1rem 2rem; border-radius:8px; box-shadow:0 4px 10px rgba(0,0,0,0.05); font-weight:500; transition:0.3s; }
  .skill:hover { transform:scale(1.05); }
  body.dark .skill { background:#1e1e1e; box-shadow:0 4px 10px rgba(255,255,255,0.05); }

  /* PORTFOLIO FILTER */
  .portfolio-filters { text-align:center; margin-bottom:2rem; }
  .portfolio-filters button { background:#38bdf8; border:none; color:#fff; padding:0.5rem 1rem; margin:0 0.5rem; border-radius:5px; cursor:pointer; transition:0.3s; }
  .portfolio-filters button:hover, .portfolio-filters button.active { background:#0ea5e9; }

  /* PORTFOLIO GRID */
  .portfolio-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:1.5rem; }
  .portfolio-item { overflow:hidden; border-radius:10px; box-shadow:0 4px 10px rgba(0,0,0,0.1); background:#fff; transition:0.3s; opacity:1; }
  .portfolio-item img { width:100%; display:block; transition:transform 0.3s ease; }
  .portfolio-item:hover img { transform:scale(1.05); }
  body.dark .portfolio-item { background:#1e1e1e; box-shadow:0 4px 10px rgba(255,255,255,0.05); }

  /* CONTACT */
  .contact { text-align:center; }
  .contact a { color:#38bdf8; font-weight:500; }
  body.dark .contact a { color:#0ea5e9; }

  /* FOOTER */
  footer { background:#0f172a; color:#cbd5e1; text-align:center; padding:2rem 1rem; margin-top:2rem; }

  /* RESPONSIVE */
  @media(max-width:600px){
    header h1 { font-size:2rem; }
    nav a { display:block; margin:0.5rem 0; }
  }
</style>
</head>
<body>

<!-- HEADER -->
<header>
  <h1>Your Name</h1>
  <p>Professional Photographer | Creative Visual Storyteller</p>
  <nav>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#portfolio">Portfolio</a>
    <a href="#contact">Contact</a>
  </nav>
  <button class="toggle-btn" onclick="toggleDarkMode()">Dark Mode</button>
</header>

<!-- ABOUT -->
<section id="about" class="about">
  <h2>About Me</h2>
  <p>Hello! I’m a professional photographer and visual storyteller. I help brands and individuals tell their story through captivating imagery. I specialize in portrait, landscape, and product photography.</p>
</section>

<!-- SKILLS -->
<section id="skills">
  <h2>Skills & Expertise</h2>
  <div class="skills">
    <div class="skill">Photography</div>
    <div class="skill">Photo Editing (Photoshop, Lightroom)</div>
    <div class="skill">Graphic Design</div>
    <div class="skill">Branding & Visual Identity</div>
    <div class="skill">Social Media Content</div>
  </div>
</section>

<!-- PORTFOLIO -->
<section id="portfolio">
  <h2>Portfolio</h2>
  <div class="portfolio-filters">
    <button class="active" onclick="filterPortfolio('all')">All</button>
    <button onclick="filterPortfolio('portrait')">Portraits</button>
    <button onclick="filterPortfolio('landscape')">Landscapes</button>
    <button onclick="filterPortfolio('product')">Products</button>
  </div>
  <div class="portfolio-grid">
    <div class="portfolio-item" data-category="portrait"><img src="https://via.placeholder.com/400x300?text=Portrait+1" alt="Portrait 1"></div>
    <div class="portfolio-item" data-category="landscape"><img src="https://via.placeholder.com/400x300?text=Landscape+1" alt="Landscape 1"></div>
    <div class="portfolio-item" data-category="product"><img src="https://via.placeholder.com/400x300?text=Product+1" alt="Product 1"></div>
    <div class="portfolio-item" data-category="portrait"><img src="https://via.placeholder.com/400x300?text=Portrait+2" alt="Portrait 2"></div>
    <div class="portfolio-item" data-category="landscape"><img src="https://via.placeholder.com/400x300?text=Landscape+2" alt="Landscape 2"></div>
    <div class="portfolio-item" data-category="product"><img src="https://via.placeholder.com/400x300?text=Product+2" alt="Product 2"></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="contact">
  <h2>Contact Me</h2>
  <p>Email: <a href="mailto:yourname@example.com">yourname@example.com</a></p>
  <p>LinkedIn: <a href="https://linkedin.com/in/yourprofile" target="_blank">linkedin.com/in/yourprofile</a></p>
  <p>Instagram: <a href="https://instagram.com/yourusername" target="_blank">@yourusername</a></p>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2026 Your Name. All rights reserved.</p>
</footer>

<!-- SCRIPT -->
<script>
  // Dark Mode Toggle
  function toggleDarkMode() {
    document.body.classList.toggle('dark');
  }

  // Portfolio Filter
  function filterPortfolio(category) {
    const items = document.querySelectorAll('.portfolio-item');
    const buttons = document.querySelectorAll('.portfolio-filters button');
    buttons.forEach(btn => btn.classList.remove('active'));
    event.target.classList.add('active');

    items.forEach(item => {
      if(category === 'all' || item.getAttribute('data-category') === category) {
        item.style.display = 'block';
      } else {
        item.style.display = 'none';
      }
    });
  }
</script>

</body>
</html>
