
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Ghulam Shabir - Information Technology Student, Full-Stack Developer and Junior Cybersecurity Analyst.">
<title>Ghulam Shabir | Developer Portfolio</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');

:root {
  --bg: #f7f8fa;
  --surface: #ffffff;
  --text: #18212f;
  --muted: #697586;
  --line: #e4e8ed;
  --accent: #2563eb;
  --soft: #edf3ff;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'DM Sans', sans-serif;
  line-height: 1.7;
}

a { color: inherit; text-decoration: none; }

.container {
  width: min(1080px, 90%);
  margin: auto;
}

/* NAVIGATION */

header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(255,255,255,.94);
  border-bottom: 1px solid var(--line);
  backdrop-filter: blur(12px);
}

nav {
  min-height: 72px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 22px;
  font-weight: 700;
}

.logo span { color: var(--accent); }

.nav-links {
  display: flex;
  align-items: center;
  gap: 28px;
  list-style: none;
}

.nav-links a {
  font-size: 14px;
  color: var(--muted);
  transition: .2s;
}

.nav-links a:hover { color: var(--accent); }

.menu-btn {
  display: none;
  border: 1px solid var(--line);
  background: white;
  padding: 8px 12px;
  border-radius: 7px;
  cursor: pointer;
  font-size: 20px;
}

/* HERO */

.hero {
  padding: 105px 0 90px;
  border-bottom: 1px solid var(--line);
}

.hero-content {
  max-width: 760px;
}

.availability {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  background: #eaf7ee;
  color: #287a43;
  padding: 7px 13px;
  border-radius: 30px;
  font-size: 12px;
  font-weight: 600;
  margin-bottom: 25px;
}

.dot {
  width: 8px;
  height: 8px;
  background: #35a45b;
  border-radius: 50%;
}

.hero h1 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(42px, 7vw, 76px);
  line-height: 1.12;
  letter-spacing: -3px;
  margin-bottom: 22px;
}

.hero h1 span { color: var(--accent); }

.hero-description {
  max-width: 650px;
  color: var(--muted);
  font-size: 17px;
  margin-bottom: 30px;
}

.hero-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.btn {
  display: inline-block;
  padding: 12px 21px;
  border-radius: 7px;
  font-weight: 600;
  font-size: 14px;
  transition: .2s;
}

.btn-primary {
  background: var(--accent);
  color: white;
}

.btn-primary:hover { background: #174fc2; }

.btn-outline {
  border: 1px solid var(--line);
  background: white;
}

.btn-outline:hover {
  border-color: var(--accent);
  color: var(--accent);
}

/* SECTIONS */

section { padding: 85px 0; }

.section-heading {
  margin-bottom: 35px;
}

.section-label {
  color: var(--accent);
  text-transform: uppercase;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.section-heading h2 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 34px;
  letter-spacing: -1px;
  margin-top: 7px;
}

.section-description {
  color: var(--muted);
  max-width: 650px;
  margin-top: 10px;
}

/* ABOUT */

.about-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 50px;
}

.about-text p {
  color: var(--muted);
  margin-bottom: 17px;
}

.info-card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 25px;
}

.info-row {
  padding: 13px 0;
  border-bottom: 1px solid var(--line);
}

.info-row:last-child { border: none; }

.info-row small {
  display: block;
  color: var(--muted);
  font-size: 12px;
}

.info-row strong {
  font-size: 14px;
}

/* SKILLS */

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 17px;
}

.skill-card {
  padding: 24px;
  border: 1px solid var(--line);
  background: var(--surface);
  border-radius: 10px;
  transition: .2s;
}

.skill-card:hover {
  border-color: #a8bff5;
  transform: translateY(-3px);
}

.skill-card h3 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 18px;
  margin-bottom: 13px;
}

.skill-card p {
  color: var(--muted);
  font-size: 14px;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 15px;
}

.tag {
  padding: 5px 10px;
  border-radius: 5px;
  background: var(--soft);
  color: #2855a4;
  font-size: 12px;
  font-weight: 600;
}

/* PROJECTS */

.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 18px;
}

.project-card {
  background: white;
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 26px;
  transition: .2s;
}

.project-card:hover {
  border-color: #a8bff5;
  transform: translateY(-3px);
}

.project-number {
  color: var(--accent);
  font-size: 13px;
  font-weight: 700;
}

.project-card h3 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 20px;
  margin: 12px 0 9px;
}

.project-card p {
  color: var(--muted);
  font-size: 14px;
  margin-bottom: 18px;
}

.project-link {
  color: var(--accent);
  font-weight: 600;
  font-size: 13px;
}

/* EDUCATION */

.education-card {
  padding: 28px;
  background: white;
  border: 1px solid var(--line);
  border-left: 4px solid var(--accent);
  border-radius: 9px;
}

.education-card h3 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 21px;
}

.education-card p {
  color: var(--muted);
  font-size: 14px;
}

/* CYBERSECURITY */

.cyber-card {
  background: #18283e;
  color: white;
  padding: 35px;
  border-radius: 12px;
}

.cyber-card p {
  color: #c2ccda;
  max-width: 720px;
  margin: 13px 0 20px;
}

.cyber-card .tag {
  background: #2b405d;
  color: #dce8ff;
}

/* CONTACT */

.contact-box {
  background: white;
  border: 1px solid var(--line);
  padding: 38px;
  border-radius: 12px;
}

.contact-box p {
  color: var(--muted);
  margin: 12px 0 22px;
}

.contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

footer {
  border-top: 1px solid var(--line);
  padding: 25px 0;
  color: var(--muted);
  font-size: 13px;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
}

/* MOBILE */

@media(max-width: 760px) {
  .menu-btn { display: block; }

  .nav-links {
    display: none;
    position: absolute;
    top: 72px;
    left: 0;
    right: 0;
    background: white;
    padding: 22px 5%;
    flex-direction: column;
    align-items: flex-start;
    border-bottom: 1px solid var(--line);
    gap: 18px;
  }

  .nav-links.active { display: flex; }

  .hero { padding: 75px 0; }

  .hero h1 { letter-spacing: -2px; }

  section { padding: 65px 0; }

  .about-grid,
  .skills-grid,
  .projects-grid {
    grid-template-columns: 1fr;
  }

  .about-grid { gap: 25px; }

  .section-heading h2 { font-size: 29px; }

  .contact-box { padding: 25px; }
}

@media(prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  * { transition: none !important; }
}
</style>
</head>

<body>

<header>
  <div class="container">
    <nav>
      <a href="#home" class="logo">GS<span>.</span></a>

      <button class="menu-btn" id="menuBtn" aria-label="Toggle navigation" aria-expanded="false">
        ☰
      </button>

      <ul class="nav-links" id="navLinks">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#education">Education</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </div>
</header>

<main>

<!-- HERO -->

<div class="hero" id="home">
  <div class="container">
    <div class="hero-content">

      <div class="availability">
        <span class="dot"></span>
        Open to learning and collaboration
      </div>

      <h1>Hello, I'm<br><span>Ghulam Shabir.</span></h1>

      <p class="hero-description">
        I'm an Information Technology student interested in
        Full-Stack Development and Cybersecurity. I enjoy
        learning new technologies, building practical projects,
        and improving my programming skills.
      </p>

      <div class="hero-buttons">
        <a href="#projects" class="btn btn-primary">Explore My Work</a>
        <a href="#contact" class="btn btn-outline">Get in Touch</a>
      </div>

    </div>
  </div>
</div>

<!-- ABOUT -->

<section id="about">
  <div class="container">

    <div class="section-heading">
      <span class="section-label">Introduction</span>
      <h2>About Me</h2>
    </div>

    <div class="about-grid">

      <div class="about-text">
        <p>
          My name is Ghulam Shabir. I am currently a second-year
          Information Technology student at the University of Sindh.
          My interest in technology started with programming and
          gradually developed into web development and cybersecurity.
        </p>

        <p>
          I have studied C++ and am continuing to improve my
          knowledge of Python, JavaScript, HTML, and CSS.
          I enjoy understanding how applications work and
          experimenting with ideas through small projects.
        </p>

        <p>
          Apart from university, I also teach Biology at school.
          Teaching has helped me improve my communication,
          confidence, and ability to explain ideas clearly.
        </p>

        <p>
          My current focus is to become a capable Full-Stack
          Developer while building a strong foundation in
          cybersecurity.
        </p>
      </div>

      <div class="info-card">

        <div class="info-row">
          <small>Name</small>
          <strong>Ghulam Shabir</strong>
        </div>

        <div class="info-row">
          <small>Education</small>
          <strong>Information Technology</strong>
        </div>

        <div class="info-row">
          <small>University</small>
          <strong>University of Sindh</strong>
        </div>

        <div class="info-row">
          <small>Location</small>
          <strong>Sindh, Pakistan</strong>
        </div>

        <div class="info-row">
          <small>Professional Interests</small>
          <strong>Development & Cybersecurity</strong>
        </div>

      </div>
    </div>
  </div>
</section>

<!-- SKILLS -->

<section id="skills">
  <div class="container">

    <div class="section-heading">
      <span class="section-label">What I Work With</span>
      <h2>Technical Skills</h2>
      <p class="section-description">
        Technologies and tools I have studied or am currently
        practising as part of my development journey.
      </p>
    </div>

    <div class="skills-grid">

      <div class="skill-card">
        <h3>Programming</h3>
        <p>Building programming logic and solving problems.</p>
        <div class="tags">
          <span class="tag">C++</span>
          <span class="tag">Python</span>
          <span class="tag">JavaScript</span>
        </div>
      </div>

      <div class="skill-card">
        <h3>Web Development</h3>
        <p>Creating website layouts and interactive interfaces.</p>
        <div class="tags">
          <span class="tag">HTML5</span>
          <span class="tag">CSS3</span>
          <span class="tag">JavaScript</span>
        </div>
      </div>

      <div class="skill-card">
        <h3>Tools & Databases</h3>
        <p>Working with development tools and database concepts.</p>
        <div class="tags">
          <span class="tag">Git</span>
          <span class="tag">GitHub</span>
          <span class="tag">VS Code</span>
          <span class="tag">SQL</span>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- PROJECTS -->

<section id="projects">
  <div class="container">

    <div class="section-heading">
      <span class="section-label">My Work</span>
      <h2>Projects & Practice</h2>
      <p class="section-description">
        A few areas where I am applying my knowledge and
        developing practical experience.
      </p>
    </div>

    <div class="projects-grid">

      <article class="project-card">
        <span class="project-number">PROJECT 01</span>
        <h3>Personal Portfolio</h3>
        <p>
          A personal website to introduce myself, present
          my technical interests, and share my development journey.
        </p>
        <a class="project-link"
           href="https://github.com/ghulamshabir-dev/ghulam-shabir-portfolio"
           target="_blank" rel="noopener">
          View Repository →
        </a>
      </article>

      <article class="project-card">
        <span class="project-number">PROJECT 02</span>
        <h3>Business Management System</h3>
        <p>
          Exploring a web-based solution to help small
          businesses and coaching centres manage everyday tasks.
        </p>
        <span class="tag">In Development</span>
      </article>

      <article class="project-card">
        <span class="project-number">PROJECT 03</span>
        <h3>Student Marketplace</h3>
        <p>
          Exploring an online platform concept designed
          to connect students with useful services and resources.
        </p>
        <span class="tag">Project Idea</span>
      </article>

      <article class="project-card">
        <span class="project-number">PROJECT 04</span>
        <h3>Programming Practice</h3>
        <p>
          Small programming exercises and experiments
          to improve my understanding of C++, Python,
          and JavaScript.
        </p>
        <span class="tag">Ongoing Learning</span>
      </article>

    </div>
  </div>
</section>

<!-- EDUCATION -->

<section id="education">
  <div class="container">

    <div class="section-heading">
      <span class="section-label">Academic Background</span>
      <h2>Education & Experience</h2>
    </div>

    <div class="education-card">
      <h3>University of Sindh</h3>
      <p>Information Technology</p>
      <p>Second-Year Student</p>
      <br>
      <h3>Teaching Experience</h3>
      <p>School Teacher – Biology</p>
      <p>
        Developing communication, presentation,
        and knowledge-sharing skills through teaching.
      </p>
    </div>

  </div>
</section>

<!-- CYBERSECURITY -->

<section>
  <div class="container">
    <div class="cyber-card">

      <span class="section-label" style="color:#9dbdff;">
        Additional Interest
      </span>

      <h2 style="font-family:'Space Grotesk';font-size:30px;margin-top:10px;">
        Cybersecurity
      </h2>

      <p>
        Alongside software development, I am interested
        in understanding information security, system
        protection, and cybersecurity fundamentals.

        I have earned a Junior Cybersecurity Analyst Badge
        and continue to develop my knowledge in this field.
      </p>

      <div class="tags">
        <span class="tag">Information Security</span>
        <span class="tag">Security Fundamentals</span>
        <span class="tag">Defensive Security</span>
      </div>

    </div>
  </div>
</section>

<!-- CONTACT -->

<section id="contact">
  <div class="container">

    <div class="section-heading">
      <span class="section-label">Contact</span>
      <h2>Let's Connect</h2>
    </div>

    <div class="contact-box">

      <h3 style="font-family:'Space Grotesk';font-size:24px;">
        Have an idea or want to connect?
      </h3>

      <p>
        I am interested in connecting with students,
        developers, and technology enthusiasts.
        Feel free to visit my profiles.
      </p>

      <div class="contact-links">

        <a class="btn btn-primary"
           href="https://github.com/ghulamshabir-dev"
           target="_blank" rel="noopener">
          GitHub
        </a>

        <a class="btn btn-outline"
           href="https://www.linkedin.com/"
           target="_blank" rel="noopener">
          LinkedIn
        </a>

        <a class="btn btn-outline"
           href="mailto:YOUR_EMAIL@example.com">
          Email Me
        </a>

      </div>

    </div>
  </div>
</section>

</main>

<footer>
  <div class="container footer-content">
    <span>© 2026 Ghulam Shabir</span>
    <span>Built with HTML, CSS & JavaScript.</span>
  </div>
</footer>

<script>
const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", function () {
  navLinks.classList.toggle("active");

  const isOpen = navLinks.classList.contains("active");
  menuBtn.setAttribute("aria-expanded", isOpen);
  menuBtn.textContent = isOpen ? "✕" : "☰";
});

document.querySelectorAll(".nav-links a").forEach(function(link) {
  link.addEventListener("click", function() {
    navLinks.classList.remove("active");
    menuBtn.textContent = "☰";
    menuBtn.setAttribute("aria-expanded", "false");
  });
});
</script>

</body>
</html>
