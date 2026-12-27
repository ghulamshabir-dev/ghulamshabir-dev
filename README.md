
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f3f0e8">
<title>Ghulam Shabir — Developer Portfolio</title>
<meta name="description" content="Ghulam Shabir — IT student, aspiring full-stack developer and junior cybersecurity analyst.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:wght@400;500;600;700;800&family=Playfair+Display:ital,wght@0,600;0,700;1,600&display=swap" rel="stylesheet">

<style>
:root {
  --paper: #f3f0e8;
  --ink: #20251f;
  --green: #284b3a;
  --orange: #d66b43;
  --muted: #77796f;
  --line: #d8d5ca;
  --white: #fffefa;
  --mono: "DM Mono", monospace;
  --sans: "DM Sans", sans-serif;
  --serif: "Playfair Display", serif;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  background: var(--paper);
  color: var(--ink);
  font-family: var(--sans);
  overflow-x: hidden;
}

a { color: inherit; text-decoration: none; }

.container {
  width: min(1120px, 88%);
  margin: auto;
}

/* NAVIGATION */

nav {
  height: 82px;
  border-bottom: 1px solid var(--line);
  display: flex;
  align-items: center;
}

.nav-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.logo {
  font-size: 22px;
  font-weight: 800;
  letter-spacing: -1.5px;
}

.logo span { color: var(--orange); }

.nav-links {
  display: flex;
  gap: 30px;
  list-style: none;
}

.nav-links a {
  font-size: 12px;
  font-weight: 600;
  color: var(--muted);
  transition: .2s;
}

.nav-links a:hover { color: var(--orange); }

.nav-contact {
  border: 1px solid var(--ink);
  padding: 11px 18px;
  font-family: var(--mono);
  font-size: 11px;
  transition: .25s;
}

.nav-contact:hover {
  background: var(--green);
  color: white;
  border-color: var(--green);
}

.menu-btn {
  display: none;
  background: none;
  border: none;
  font-size: 25px;
  cursor: pointer;
}

/* HERO */

.hero {
  min-height: 680px;
  padding: 105px 0 85px;
  display: flex;
  align-items: center;
  position: relative;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.35fr .65fr;
  gap: 55px;
  align-items: center;
}

.eyebrow {
  font-family: var(--mono);
  color: var(--orange);
  font-size: 11px;
  letter-spacing: 2px;
  margin-bottom: 25px;
}

.hero h1 {
  font-size: clamp(55px, 8vw, 100px);
  line-height: .98;
  letter-spacing: -7px;
  font-weight: 800;
  max-width: 750px;
}

.hero h1 em {
  font-family: var(--serif);
  font-weight: 600;
  color: var(--green);
  letter-spacing: -5px;
}

.hero-description {
  max-width: 510px;
  margin-top: 30px;
  color: var(--muted);
  font-size: 15px;
  line-height: 1.9;
}

.hero-actions {
  display: flex;
  gap: 14px;
  margin-top: 35px;
  flex-wrap: wrap;
}

.btn {
  display: inline-block;
  padding: 15px 23px;
  font-size: 12px;
  font-weight: 700;
  transition: .25s;
}

.btn-dark {
  background: var(--green);
  color: white;
}

.btn-dark:hover {
  background: var(--orange);
  transform: translateY(-3px);
}

.btn-outline {
  border: 1px solid var(--line);
}

.btn-outline:hover {
  border-color: var(--green);
  color: var(--green);
}

.hero-card {
  background: var(--green);
  color: white;
  padding: 25px;
  min-height: 350px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  overflow: hidden;
}

.hero-card::after {
  content: "GS";
  position: absolute;
  font-size: 175px;
  font-weight: 800;
  letter-spacing: -15px;
  color: rgba(255,255,255,.055);
  right: -5px;
  top: 65px;
}

.card-top, .card-bottom {
  position: relative;
  z-index: 1;
}

.card-top {
  font-family: var(--mono);
  font-size: 10px;
  color: #c4d4c8;
  letter-spacing: 1px;
}

.card-symbol {
  font-family: var(--serif);
  font-size: 105px;
  line-height: 1;
  color: #f1b18b;
}

.card-bottom h3 {
  font-size: 19px;
  margin-bottom: 7px;
}

.card-bottom p {
  font-family: var(--mono);
  font-size: 10px;
  color: #c4d4c8;
}

.hero-location {
  margin-top: 20px;
  font-family: var(--mono);
  font-size: 10px;
  color: var(--muted);
}

/* TICKER */

.ticker {
  background: var(--orange);
  color: white;
  padding: 18px 0;
  overflow: hidden;
  white-space: nowrap;
}

.ticker-track {
  display: flex;
  width: max-content;
  animation: ticker 28s linear infinite;
}

.ticker span {
  font-family: var(--mono);
  font-size: 12px;
  margin-right: 50px;
  letter-spacing: 2px;
}

@keyframes ticker {
  to { transform: translateX(-50%); }
}

/* SECTION COMMON */

section.content-section {
  padding: 105px 0;
  border-bottom: 1px solid var(--line);
}

.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  margin-bottom: 55px;
}

.section-number {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--orange);
  margin-bottom: 15px;
}

.section-heading h2 {
  font-size: clamp(38px, 5vw, 60px);
  letter-spacing: -3px;
  line-height: 1;
}

.section-heading h2 em {
  font-family: var(--serif);
  color: var(--green);
  font-weight: 600;
}

.section-note {
  font-family: var(--mono);
  font-size: 10px;
  color: var(--muted);
}

/* ABOUT */

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 90px;
}

.about-text {
  font-size: 18px;
  line-height: 1.9;
  color: #55594f;
}

.about-text strong { color: var(--green); }

.about-details {
  border-top: 1px solid var(--line);
}

.detail-row {
  display: flex;
  justify-content: space-between;
  padding: 18px 0;
  border-bottom: 1px solid var(--line);
  gap: 15px;
}

.detail-row span:first-child {
  font-family: var(--mono);
  color: var(--muted);
  font-size: 10px;
}

.detail-row span:last-child {
  font-size: 12px;
  font-weight: 700;
  text-align: right;
}

/* SKILLS */

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.skill-card {
  padding: 30px;
  background: var(--white);
  border: 1px solid var(--line);
  min-height: 205px;
  transition: .3s;
}

.skill-card:hover {
  transform: translateY(-5px);
  border-color: var(--green);
}

.skill-index {
  font-family: var(--mono);
  color: var(--orange);
  font-size: 11px;
}

.skill-card h3 {
  margin: 28px 0 12px;
  font-size: 19px;
}

.skill-card p {
  color: var(--muted);
  font-size: 12px;
  line-height: 1.8;
}

/* PROJECTS */

.projects {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px;
}

.project {
  background: var(--white);
  border: 1px solid var(--line);
  transition: .3s;
}

.project:hover {
  transform: translateY(-5px);
  border-color: var(--green);
}

.project-art {
  height: 235px;
  background: var(--green);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.project:nth-child(2) .project-art {
  background: #d6a17f;
  color: var(--ink);
}

.project:nth-child(3) .project-art {
  background: #343a36;
}

.project:nth-child(4) .project-art {
  background: #e5dfd0;
  color: var(--green);
}

.project-art strong {
  font-family: var(--serif);
  font-size: 75px;
  font-weight: 600;
}

.project-art small {
  position: absolute;
  top: 20px;
  left: 20px;
  font-family: var(--mono);
  font-size: 10px;
}

.project-info { padding: 25px; }

.project-info h3 {
  font-size: 20px;
  margin-bottom: 10px;
}

.project-info p {
  color: var(--muted);
  font-size: 12px;
  line-height: 1.8;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 20px;
}

.project-tags span {
  font-family: var(--mono);
  font-size: 9px;
  padding: 7px 10px;
  background: var(--paper);
}

/* JOURNEY */

.journey {
  border-top: 1px solid var(--line);
}

.journey-item {
  display: grid;
  grid-template-columns: 150px 1fr;
  padding: 28px 0;
  border-bottom: 1px solid var(--line);
}

.journey-date {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--orange);
}

.journey-info h3 {
  font-size: 19px;
  margin-bottom: 8px;
}

.journey-info p {
  font-size: 12px;
  color: var(--muted);
  line-height: 1.8;
}

/* CONTACT */

.contact {
  padding: 110px 0;
  background: var(--green);
  color: white;
}

.contact .section-number { color: #efad87; }

.contact h2 {
  font-size: clamp(48px, 8vw, 90px);
  line-height: 1;
  letter-spacing: -5px;
  margin: 20px 0 25px;
}

.contact h2 em {
  color: #f0b28e;
  font-family: var(--serif);
}

.contact-description {
  color: #c7d2ca;
  max-width: 460px;
  font-size: 14px;
  line-height: 1.9;
}

.contact-links {
  display: flex;
  gap: 13px;
  flex-wrap: wrap;
  margin-top: 35px;
}

.contact-links a {
  border: 1px solid rgba(255,255,255,.35);
  padding: 14px 20px;
  font-family: var(--mono);
  font-size: 11px;
  transition: .2s;
}

.contact-links a:hover {
  background: white;
  color: var(--green);
}

/* FOOTER */

footer {
  padding: 25px 0;
  background: var(--green);
  color: #b8c6bc;
  border-top: 1px solid rgba(255,255,255,.15);
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  gap: 15px;
  font-family: var(--mono);
  font-size: 10px;
}

/* ANIMATION */

.reveal {
  opacity: 0;
  transform: translateY(22px);
  transition: opacity .7s ease, transform .7s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

@media(max-width: 800px) {
  .hero-grid { grid-template-columns: 1fr; }
  .hero { padding: 75px 0; }
  .hero-card { min-height: 280px; }
  .about-grid { grid-template-columns: 1fr; gap: 40px; }
  .skills-grid { grid-template-columns: 1fr 1fr; }
  .nav-links {
    display: none;
    position: absolute;
    top: 81px;
    left: 0;
    width: 100%;
    background: var(--paper);
    padding: 25px 6%;
    flex-direction: column;
    border-bottom: 1px solid var(--line);
    z-index: 10;
  }
  .nav-links.active { display: flex; }
  .menu-btn { display: block; }
  .nav-contact { display: none; }
}

@media(max-width: 550px) {
  .container { width: 90%; }
  .hero h1 { font-size: 58px; letter-spacing: -4px; }
  .hero h1 em { letter-spacing: -3px; }
  .skills-grid, .projects { grid-template-columns: 1fr; }
  .section-heading { align-items: start; flex-direction: column; gap: 15px; }
  .journey-item { grid-template-columns: 90px 1fr; gap: 12px; }
  .contact h2 { letter-spacing: -3px; }
  .footer-inner { flex-direction: column; }
}

@media(prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
</head>

<body>

<nav>
  <div class="container nav-inner">
    <a href="#" class="logo">GS<span>.</span></a>

    <ul class="nav-links" id="navLinks">
      <li><a href="#about">ABOUT</a></li>
      <li><a href="#skills">SKILLS</a></li>
      <li><a href="#projects">PROJECTS</a></li>
      <li><a href="#journey">JOURNEY</a></li>
    </ul>

    <a href="#contact" class="nav-contact">LET'S TALK ↗</a>
    <button class="menu-btn" id="menuBtn" aria-label="Toggle navigation">☰</button>
  </div>
</nav>

<main>

<!-- HERO -->

<header class="hero">
  <div class="container hero-grid">

    <div class="reveal">
      <p class="eyebrow">INDEPENDENT THINKER · DEVELOPER IN PROGRESS</p>

      <h1>
        Ghulam<br>
        <em>Shabir.</em>
      </h1>

      <p class="hero-description">
        I'm an Information Technology student exploring the
        intersection of web development and cybersecurity.
        I enjoy turning ideas into practical digital experiences
        and learning how technology works behind the scenes.
      </p>

      <div class="hero-actions">
        <a href="#projects" class="btn btn-dark">EXPLORE MY WORK ↗</a>
        <a href="#about" class="btn btn-outline">MORE ABOUT ME</a>
      </div>

      <p class="hero-location">BASED IN SINDH, PAKISTAN · OPEN TO LEARNING & COLLABORATION</p>
    </div>

    <div class="hero-card reveal">
      <div class="card-top">PERSONAL IDENTITY / 001</div>

      <div class="card-symbol">GS.</div>

      <div class="card-bottom">
        <h3>Curious by nature.</h3>
        <p>BUILD · LEARN · IMPROVE</p>
      </div>
    </div>

  </div>
</header>

<!-- MOVING TEXT -->

<div class="ticker">
  <div class="ticker-track">
    <span>FULL STACK DEVELOPMENT ✳</span>
    <span>CYBERSECURITY ✳</span>
    <span>CREATIVE THINKING ✳</span>
    <span>CONTINUOUS LEARNING ✳</span>
    <span>FULL STACK DEVELOPMENT ✳</span>
    <span>CYBERSECURITY ✳</span>
    <span>CREATIVE THINKING ✳</span>
    <span>CONTINUOUS LEARNING ✳</span>
  </div>
</div>

<!-- ABOUT -->

<section class="content-section" id="about">
  <div class="container">

    <div class="section-heading reveal">
      <div>
        <p class="section-number">01 / THE PERSON</p>
        <h2>A little <em>about me.</em></h2>
      </div>
      <p class="section-note">BEHIND THE SCREEN</p>
    </div>

    <div class="about-grid">
      <div class="about-text reveal">
        I'm <strong>Ghulam Shabir</strong>, an IT student at the
        University of Sindh.

        <br><br>

        My interests lie in building websites, understanding
        software systems and exploring the world of digital security.

        <br><br>

        Currently, I'm developing my skills in full-stack
        development while building a foundation in cybersecurity.

        <br><br>

        I believe good developers never stop learning.
      </div>

      <div class="about-details reveal">
        <div class="detail-row">
          <span>NAME</span>
          <span>Ghulam Shabir</span>
        </div>
        <div class="detail-row">
          <span>EDUCATION</span>
          <span>BS Information Technology</span>
        </div>
        <div class="detail-row">
          <span>UNIVERSITY</span>
          <span>University of Sindh</span>
        </div>
        <div class="detail-row">
          <span>FOCUS</span>
          <span>Full Stack Development</span>
        </div>
        <div class="detail-row">
          <span>ALSO EXPLORING</span>
          <span>Cybersecurity</span>
        </div>
        <div class="detail-row">
          <span>LOCATION</span>
          <span>Sindh, Pakistan</span>
        </div>
      </div>
    </div>

  </div>
</section>

<!-- SKILLS -->

<section class="content-section" id="skills">
  <div class="container">

    <div class="section-heading reveal">
      <div>
        <p class="section-number">02 / TOOLBOX</p>
        <h2>Things I <em>work with.</em></h2>
      </div>
      <p class="section-note">ALWAYS EXPANDING</p>
    </div>

    <div class="skills-grid">

      <div class="skill-card reveal">
        <span class="skill-index">01 — FRONTEND</span>
        <h3>Web Development</h3>
        <p>HTML5, CSS3, JavaScript, responsive layouts and user interface development.</p>
      </div>

      <div class="skill-card reveal">
        <span class="skill-index">02 — PROGRAMMING</span>
        <h3>Programming</h3>
        <p>Python and C++. Building programming fundamentals and problem-solving skills.</p>
      </div>

      <div class="skill-card reveal">
        <span class="skill-index">03 — DATA</span>
        <h3>Databases</h3>
        <p>SQL, database concepts, relational models and data management.</p>
      </div>

      <div class="skill-card reveal">
        <span class="skill-index">04 — SECURITY</span>
        <h3>Cybersecurity</h3>
        <p>Learning security fundamentals, digital protection and cybersecurity practices.</p>
      </div>

      <div class="skill-card reveal">
        <span class="skill-index">05 — WORKFLOW</span>
        <h3>Developer Tools</h3>
        <p>Git, GitHub, VS Code and modern development workflows.</p>
      </div>

      <div class="skill-card reveal">
        <span class="skill-index">06 — DIRECTION</span>
        <h3>Full Stack</h3>
        <p>Exploring frontend, backend development, APIs and complete web applications.</p>
      </div>

    </div>
  </div>
</section>

<!-- PROJECTS -->

<section class="content-section" id="projects">
  <div class="container">

    <div class="section-heading reveal">
      <div>
        <p class="section-number">03 / SELECTED WORK</p>
        <h2>Ideas into <em>projects.</em></h2>
      </div>
      <p class="section-note">BUILDING MY EXPERIENCE</p>
    </div>

    <div class="projects">

      <article class="project reveal">
        <div class="project-art">
          <small>PROJECT / 001</small>
          <strong>GS.</strong>
        </div>
        <div class="project-info">
          <h3>Personal Portfolio</h3>
          <p>A personal space to present my background, technical interests and development journey.</p>
          <div class="project-tags">
            <span>HTML</span><span>CSS</span><span>JAVASCRIPT</span>
          </div>
        </div>
      </article>

      <article class="project reveal">
        <div class="project-art">
          <small>PROJECT / 002</small>
          <strong>LOCAL.</strong>
        </div>
        <div class="project-info">
          <h3>Student Marketplace</h3>
          <p>A marketplace concept focused on connecting Pakistani students through useful digital services.</p>
          <div class="project-tags">
            <span>WEB DEVELOPMENT</span><span>UI DESIGN</span>
          </div>
        </div>
      </article>

      <article class="project reveal">
        <div class="project-art">
          <small>PROJECT / 003</small>
          <strong>SECURE.</strong>
        </div>
        <div class="project-info">
          <h3>Cybersecurity Learning</h3>
          <p>A learning journey focused on cybersecurity concepts, digital safety and security awareness.</p>
          <div class="project-tags">
            <span>CYBERSECURITY</span><span>LEARNING</span>
          </div>
        </div>
      </article>

      <article class="project reveal">
        <div class="project-art">
          <small>PROJECT / 004</small>
          <strong>MANAGE.</strong>
        </div>
        <div class="project-info">
          <h3>Business Management Tool</h3>
          <p>A web application concept for helping small businesses organize everyday information and records.</p>
          <div class="project-tags">
            <span>DATABASE</span><span>WEB APP</span>
          </div>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- JOURNEY -->

<section class="content-section" id="journey">
  <div class="container">

    <div class="section-heading reveal">
      <div>
        <p class="section-number">04 / MY JOURNEY</p>
        <h2>Learning in <em>progress.</em></h2>
      </div>
      <p class="section-note">THE ROAD AHEAD</p>
    </div>

    <div class="journey">

      <div class="journey-item reveal">
        <div class="journey-date">EDUCATION</div>
        <div class="journey-info">
          <h3>Bachelor's in Information Technology</h3>
          <p>University of Sindh — Building academic and technical foundations in IT.</p>
        </div>
      </div>

      <div class="journey-item reveal">
        <div class="journey-date">DEVELOPMENT</div>
        <div class="journey-info">
          <h3>Full Stack Development</h3>
          <p>Learning programming, web technologies, databases and application development.</p>
        </div>
      </div>

      <div class="journey-item reveal">
        <div class="journey-date">SECURITY</div>
        <div class="journey-info">
          <h3>Junior Cybersecurity Analyst</h3>
          <p>Exploring cybersecurity with a Junior Cybersecurity Analyst badge and continued learning.</p>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">
  <div class="container reveal">

    <p class="section-number">05 / GET IN TOUCH</p>

    <h2>Have an idea?<br><em>Let's connect.</em></h2>

    <p class="contact-description">
      I'm always interested in learning, connecting with developers
      and exploring opportunities to work on meaningful projects.
    </p>

    <div class="contact-links">
      <a href="https://github.com/tahagahothi118-sketch"
         target="_blank" rel="noopener noreferrer">GITHUB ↗</a>

      <a href="https://www.linkedin.com/"
         target="_blank" rel="noopener noreferrer">LINKEDIN ↗</a>

      <a href="mailto:YOUR_EMAIL@example.com">EMAIL ↗</a>
    </div>

  </div>
</section>

</main>

<footer>
  <div class="container footer-inner">
    <span>© <span id="year"></span> GHULAM SHABIR.</span>
    <span>DESIGNED WITH PURPOSE · BUILT WITH CODE.</span>
    <span>BACK TO TOP ↑</span>
  </div>
</footer>

<script>
  // Mobile navigation
  const menuBtn = document.getElementById("menuBtn");
  const navLinks = document.getElementById("navLinks");

  menuBtn.addEventListener("click", () => {
    navLinks.classList.toggle("active");
    menuBtn.textContent =
      navLinks.classList.contains("active") ? "×" : "☰";
  });

  document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", () => {
      navLinks.classList.remove("active");
      menuBtn.textContent = "☰";
    });
  });

  // Scroll reveal animation
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add("visible");
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  document.querySelectorAll(".reveal").forEach(element => {
    observer.observe(element);
  });

  // Current year
  document.getElementById("year").textContent =
    new Date().getFullYear();
</script>

</body>
</html>
