
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090d0c">

<title>Ghulam Shabir | Developer & Cybersecurity Enthusiast</title>

<meta name="description" content="Portfolio of Ghulam Shabir, Full Stack Web Developer Intern, IT student and Junior Cybersecurity Analyst.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:wght@400;500;600;700;800;900&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --bg: #090d0c;
  --surface: #111917;
  --surface2: #17221e;
  --lime: #c6ff55;
  --white: #f4f7f0;
  --muted: #929e96;
  --line: rgba(255,255,255,.12);
  --mono: 'DM Mono', monospace;
  --font: 'DM Sans', sans-serif;
  --display: 'Space Grotesk', sans-serif;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--bg);
  color: var(--white);
  font-family: var(--font);
  overflow-x: hidden;
}

a {
  text-decoration: none;
  color: inherit;
}

.container {
  width: min(1200px, 88%);
  margin: auto;
}

/* FLOATING BACKGROUND */

.background-effects {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: -1;
}

.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: .12;
  animation: floatOrb 12s ease-in-out infinite alternate;
}

.orb.one {
  width: 380px;
  height: 380px;
  background: var(--lime);
  top: 10%;
  right: -170px;
}

.orb.two {
  width: 300px;
  height: 300px;
  background: #178f69;
  left: -160px;
  top: 55%;
  animation-delay: -5s;
}

@keyframes floatOrb {
  from { transform: translate(0,0); }
  to { transform: translate(-50px,70px); }
}

/* NAVBAR */

header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(9,13,12,.86);
  backdrop-filter: blur(18px);
  border-bottom: 1px solid var(--line);
}

.navbar {
  height: 82px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-family: var(--display);
  font-size: 28px;
  font-weight: 700;
  letter-spacing: -2px;
}

.logo span {
  color: var(--lime);
}

.nav-links {
  display: flex;
  gap: 32px;
  list-style: none;
}

.nav-links a {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--muted);
  transition: .3s;
}

.nav-links a:hover {
  color: var(--lime);
}

.nav-button {
  background: var(--lime);
  color: #10150d;
  padding: 13px 22px;
  border-radius: 4px;
  font-weight: 800;
  font-size: 12px;
  transition: .3s;
}

.nav-button:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 30px #c6ff5540;
}

.menu {
  display: none;
  border: none;
  background: none;
  color: white;
  font-size: 27px;
  cursor: pointer;
}

/* HERO */

.hero {
  min-height: 790px;
  display: flex;
  align-items: center;
  padding: 90px 0;
  position: relative;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.25fr .75fr;
  align-items: center;
  gap: 65px;
}

.status {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  border: 1px solid var(--line);
  padding: 12px 17px;
  border-radius: 50px;
  color: #c4d1c7;
  font-family: var(--mono);
  font-size: 11px;
  margin-bottom: 35px;
}

.status-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 14px var(--lime);
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  50% { opacity: .35; transform: scale(.7); }
}

.hero h1 {
  font-family: var(--display);
  font-size: clamp(65px, 8.8vw, 112px);
  line-height: .98;
  letter-spacing: -7px;
  font-weight: 700;
}

.hero h1 .highlight {
  color: var(--lime);
}

.hero-subtitle {
  margin-top: 30px;
  font-size: clamp(18px, 2vw, 23px);
  line-height: 1.5;
  color: #d4ddd6;
  max-width: 650px;
}

.hero-subtitle strong {
  color: var(--lime);
}

.hero-description {
  margin-top: 18px;
  color: var(--muted);
  line-height: 1.9;
  font-size: 16px;
  max-width: 560px;
}

.hero-buttons {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  margin-top: 35px;
}

.button-primary,
.button-secondary {
  display: inline-block;
  padding: 17px 25px;
  font-weight: 800;
  font-size: 13px;
  transition: .3s;
}

.button-primary {
  background: var(--lime);
  color: #10150d;
}

.button-secondary {
  border: 1px solid var(--line);
  color: white;
}

.button-primary:hover,
.button-secondary:hover {
  transform: translateY(-5px);
}

.button-secondary:hover {
  border-color: var(--lime);
  color: var(--lime);
}

/* HERO PROFILE CARD */

.profile-area {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

.profile-card {
  width: 100%;
  max-width: 380px;
  min-height: 420px;
  background: linear-gradient(145deg,#1b2922,#101613);
  border: 1px solid rgba(198,255,85,.24);
  padding: 30px;
  border-radius: 12px;
  position: relative;
  overflow: hidden;
  animation: cardFloat 5s ease-in-out infinite;
  box-shadow: 0 30px 100px rgba(0,0,0,.4);
}

@keyframes cardFloat {
  0%,100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-17px) rotate(1deg); }
}

.profile-card::after {
  content: "";
  position: absolute;
  width: 280px;
  height: 280px;
  border: 1px solid rgba(198,255,85,.2);
  border-radius: 50%;
  right: -120px;
  top: 90px;
  box-shadow: 0 0 0 30px rgba(198,255,85,.025),
              0 0 0 60px rgba(198,255,85,.02);
}

.card-label {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--lime);
  letter-spacing: 2px;
}

.card-initials {
  font-family: var(--display);
  font-size: 145px;
  line-height: 1;
  letter-spacing: -12px;
  margin-top: 60px;
  color: var(--lime);
  font-weight: 700;
}

.card-name {
  font-size: 22px;
  font-weight: 700;
  margin-top: 40px;
}

.card-role {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--muted);
  margin-top: 10px;
}

.floating-tag {
  position: absolute;
  background: var(--lime);
  color: #11170e;
  font-size: 11px;
  font-weight: 800;
  padding: 14px 18px;
  border-radius: 5px;
  z-index: 3;
  box-shadow: 0 10px 40px #0008;
}

.tag-one {
  top: 65px;
  right: -25px;
  animation: smallFloat 4s infinite ease-in-out;
}

.tag-two {
  bottom: 55px;
  left: -30px;
  animation: smallFloat 4s infinite ease-in-out reverse;
}

@keyframes smallFloat {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-14px); }
}

/* SECTION COMMON */

section {
  padding: 115px 0;
  border-top: 1px solid var(--line);
}

.section-top {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 20px;
  margin-bottom: 65px;
}

.section-label {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--lime);
  margin-bottom: 18px;
  letter-spacing: 2px;
}

.section-title {
  font-family: var(--display);
  font-size: clamp(42px, 6vw, 72px);
  line-height: 1.05;
  letter-spacing: -4px;
}

.section-title span {
  color: var(--lime);
}

.section-note {
  font-family: var(--mono);
  color: var(--muted);
  font-size: 11px;
}

/* ABOUT */

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
}

.about-description {
  font-size: 19px;
  line-height: 2;
  color: #b7c3ba;
}

.about-description strong {
  color: var(--lime);
}

.about-facts {
  border-top: 1px solid var(--line);
}

.fact {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  padding: 20px 0;
  border-bottom: 1px solid var(--line);
}

.fact span:first-child {
  font-family: var(--mono);
  font-size: 12px;
  color: var(--muted);
}

.fact span:last-child {
  font-size: 14px;
  font-weight: 700;
  text-align: right;
}

/* EXPERIENCE */

.experience-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.experience-card {
  background: var(--surface);
  border: 1px solid var(--line);
  padding: 35px;
  border-radius: 8px;
  position: relative;
  overflow: hidden;
  transition: .4s;
}

.experience-card:hover {
  transform: translateY(-9px);
  border-color: var(--lime);
  background: var(--surface2);
}

.experience-number {
  font-family: var(--mono);
  color: var(--lime);
  font-size: 12px;
}

.experience-card h3 {
  font-family: var(--display);
  font-size: 28px;
  margin: 35px 0 14px;
}

.experience-card p {
  font-size: 15px;
  color: var(--muted);
  line-height: 1.9;
}

.experience-card .type {
  display: inline-block;
  margin-top: 24px;
  font-family: var(--mono);
  font-size: 10px;
  padding: 10px 13px;
  border: 1px solid var(--line);
  color: var(--lime);
}

/* SKILLS */

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 15px;
}

.skill {
  padding: 30px;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: var(--surface);
  transition: .3s;
}

.skill:hover {
  background: var(--surface2);
  transform: translateY(-6px);
  border-color: var(--lime);
}

.skill .number {
  color: var(--lime);
  font-family: var(--mono);
  font-size: 12px;
}

.skill h3 {
  font-family: var(--display);
  font-size: 23px;
  margin: 26px 0 12px;
}

.skill p {
  color: var(--muted);
  font-size: 14px;
  line-height: 1.8;
}

/* JOURNEY */

.timeline {
  border-left: 1px solid rgba(198,255,85,.4);
  margin-left: 10px;
}

.timeline-item {
  padding: 0 0 55px 35px;
  position: relative;
}

.timeline-item:last-child {
  padding-bottom: 0;
}

.timeline-item::before {
  content: "";
  position: absolute;
  left: -6px;
  top: 4px;
  width: 11px;
  height: 11px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 15px var(--lime);
}

.timeline-date {
  color: var(--lime);
  font-family: var(--mono);
  font-size: 12px;
  margin-bottom: 14px;
}

.timeline-item h3 {
  font-size: 24px;
  font-family: var(--display);
  margin-bottom: 12px;
}

.timeline-item p {
  color: var(--muted);
  line-height: 1.9;
  font-size: 15px;
  max-width: 700px;
}

/* CAREER GOAL */

.goal {
  background: var(--lime);
  color: #11180f;
  padding: 75px;
  border-radius: 10px;
  position: relative;
  overflow: hidden;
}

.goal::after {
  content: "01";
  position: absolute;
  right: 15px;
  bottom: -75px;
  font-family: var(--display);
  font-size: 240px;
  font-weight: 800;
  opacity: .06;
}

.goal .section-label {
  color: #31441b;
}

.goal h2 {
  font-family: var(--display);
  font-size: clamp(42px,6vw,72px);
  letter-spacing: -4px;
  max-width: 800px;
  line-height: 1.08;
}

.goal p {
  font-size: 17px;
  max-width: 650px;
  line-height: 1.8;
  margin-top: 25px;
  color: #34412c;
}

/* CONTACT */

.contact-section {
  text-align: center;
}

.contact-section .section-title {
  font-size: clamp(48px,8vw,95px);
}

.contact-section > .container > p {
  max-width: 600px;
  margin: 25px auto;
  color: var(--muted);
  font-size: 17px;
  line-height: 1.9;
}

.contact-links {
  display: flex;
  justify-content: center;
  gap: 14px;
  flex-wrap: wrap;
  margin-top: 35px;
}

.contact-links a {
  border: 1px solid var(--line);
  padding: 17px 25px;
  font-family: var(--mono);
  font-size: 12px;
  transition: .3s;
}

.contact-links a:hover {
  color: #111;
  background: var(--lime);
  border-color: var(--lime);
  transform: translateY(-5px);
}

/* FOOTER */

footer {
  border-top: 1px solid var(--line);
  padding: 30px 0;
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  gap: 15px;
  font-family: var(--mono);
  font-size: 11px;
  color: var(--muted);
}

.footer-inner strong {
  color: var(--lime);
}

/* SCROLL ANIMATION */

.reveal {
  opacity: 0;
  transform: translateY(35px);
  transition: opacity .8s ease, transform .8s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* RESPONSIVE */

@media(max-width: 850px) {
  .hero-grid {
    grid-template-columns: 1fr;
  }

  .profile-area {
    margin-top: 25px;
  }

  .profile-card {
    max-width: 430px;
  }

  .about-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .skills-grid {
    grid-template-columns: 1fr 1fr;
  }

  .nav-links {
    display: none;
    position: absolute;
    top: 81px;
    left: 0;
    width: 100%;
    background: #101714;
    padding: 30px 6%;
    flex-direction: column;
    gap: 25px;
    border-bottom: 1px solid var(--line);
  }

  .nav-links.active {
    display: flex;
  }

  .menu {
    display: block;
  }

  .nav-button {
    display: none;
  }
}

@media(max-width: 550px) {
  .container {
    width: 90%;
  }

  .hero {
    padding: 75px 0;
  }

  .hero h1 {
    font-size: 66px;
    letter-spacing: -5px;
  }

  .profile-card {
    min-height: 350px;
  }

  .card-initials {
    font-size: 115px;
  }

  .tag-one {
    right: -8px;
  }

  .tag-two {
    left: -8px;
  }

  section {
    padding: 85px 0;
  }

  .section-title {
    font-size: 44px;
    letter-spacing: -2px;
  }

  .section-top {
    flex-direction: column;
    align-items: start;
  }

  .experience-grid,
  .skills-grid {
    grid-template-columns: 1fr;
  }

  .goal {
    padding: 40px 25px;
  }

  .goal h2 {
    font-size: 44px;
  }

  .footer-inner {
    flex-direction: column;
  }
}

@media(prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation: none !important;
    transition: none !important;
    scroll-behavior: auto !important;
  }

  .reveal {
    opacity: 1;
    transform: none;
  }
}
</style>
</head>

<body>

<div class="background-effects">
  <div class="orb one"></div>
  <div class="orb two"></div>
</div>

<header>
  <div class="container navbar">

    <a href="#" class="logo">GS<span>.</span></a>

    <ul class="nav-links" id="navLinks">
      <li><a href="#about">ABOUT</a></li>
      <li><a href="#experience">EXPERIENCE</a></li>
      <li><a href="#skills">SKILLS</a></li>
      <li><a href="#journey">EDUCATION</a></li>
      <li><a href="#contact">CONTACT</a></li>
    </ul>

    <a href="#contact" class="nav-button">LET'S CONNECT ↗</a>

    <button class="menu" id="menuBtn" aria-label="Open navigation">☰</button>
  </div>
</header>

<main>

<!-- HERO -->

<section class="hero" style="border-top:0">
  <div class="container hero-grid">

    <div class="reveal">

      <div class="status">
        <span class="status-dot"></span>
        CURRENTLY INTERNING AT TECHNIFY
      </div>

      <h1>
        GHULAM<br>
        <span class="highlight">SHABIR.</span>
      </h1>

      <p class="hero-subtitle">
        Full Stack Web Developer <strong>Intern.</strong><br>
        IT Student. Cybersecurity Enthusiast.
      </p>

      <p class="hero-description">
        I build for the web, explore technology and work towards
        a future in cybersecurity. Currently learning, building
        and gaining real-world experience at Technify Software House.
      </p>

      <div class="hero-buttons">
        <a href="#experience" class="button-primary">
          MY EXPERIENCE ↗
        </a>

        <a href="#contact" class="button-secondary">
          GET IN TOUCH
        </a>
      </div>

    </div>

    <div class="profile-area reveal">

      <div class="profile-card">
        <div class="card-label">DEVELOPER / IDENTITY_001</div>

        <div class="card-initials">GS.</div>

        <div class="card-name">Ghulam Shabir</div>

        <div class="card-role">
          BUILDING SKILLS. CREATING POSSIBILITIES.
        </div>
      </div>

      <div class="floating-tag tag-one">
        FULL STACK DEVELOPER
      </div>

      <div class="floating-tag tag-two">
        CYBERSECURITY ↗
      </div>

    </div>

  </div>
</section>

<!-- ABOUT -->

<section id="about">
  <div class="container">

    <div class="section-top reveal">
      <div>
        <div class="section-label">01 / ABOUT ME</div>
        <h2 class="section-title">Not just learning.<br><span>Building.</span></h2>
      </div>
      <div class="section-note">A LITTLE ABOUT MYSELF</div>
    </div>

    <div class="about-grid">

      <div class="about-description reveal">
        I'm <strong>Ghulam Shabir</strong>, a third-year
        Information Technology student at the University of Sindh.

        <br><br>

        My journey combines academic learning, practical development
        and teaching experience.

        <br><br>

        I have completed the fundamentals of C++ and Python and
        currently serve as a Full Stack Web Developer Intern
        at Technify Software House.

        <br><br>

        Alongside development, I have earned the Junior Cybersecurity
        Analyst badge from Cisco Networking Academy.
      </div>

      <div class="about-facts reveal">

        <div class="fact">
          <span>NAME</span>
          <span>Ghulam Shabir</span>
        </div>

        <div class="fact">
          <span>EDUCATION</span>
          <span>BS Information Technology</span>
        </div>

        <div class="fact">
          <span>YEAR</span>
          <span>Third Year</span>
        </div>

        <div class="fact">
          <span>UNIVERSITY</span>
          <span>University of Sindh</span>
        </div>

        <div class="fact">
          <span>INTERNSHIP</span>
          <span>Technify Software House</span>
        </div>

        <div class="fact">
          <span>CAREER GOAL</span>
          <span>Cybersecurity Professional</span>
        </div>

      </div>

    </div>
  </div>
</section>

<!-- EXPERIENCE -->

<section id="experience">
  <div class="container">

    <div class="section-top reveal">
      <div>
        <div class="section-label">02 / EXPERIENCE</div>
        <h2 class="section-title">Where I<br><span>gain experience.</span></h2>
      </div>
      <div class="section-note">LEARNING THROUGH ACTION</div>
    </div>

    <div class="experience-grid">

      <article class="experience-card reveal">
        <div class="experience-number">01 / PROFESSIONAL</div>

        <h3>Full Stack Web Developer Intern</h3>

        <p>
          Currently serving an internship at Technify Software House.
          Developing practical web development skills and gaining
          exposure to professional software development workflows.
        </p>

        <span class="type">TECHNIFY SOFTWARE HOUSE</span>
      </article>

      <article class="experience-card reveal">
        <div class="experience-number">02 / TEACHING</div>

        <h3>Computer Science Teacher</h3>

        <p>
          One year of teaching experience in computer subjects
          at school level. Helping students understand computer
          fundamentals and build their technical knowledge.
        </p>

        <span class="type">1 YEAR EXPERIENCE</span>
      </article>

    </div>
  </div>
</section>

<!-- SKILLS -->

<section id="skills">
  <div class="container">

    <div class="section-top reveal">
      <div>
        <div class="section-label">03 / TECHNICAL SKILLS</div>
        <h2 class="section-title">My technical<br><span>toolkit.</span></h2>
      </div>
      <div class="section-note">FUNDAMENTALS TO PRACTICE</div>
    </div>

    <div class="skills-grid">

      <div class="skill reveal">
        <div class="number">01 — WEB</div>
        <h3>Frontend Development</h3>
        <p>HTML, CSS, JavaScript and responsive web design.</p>
      </div>

      <div class="skill reveal">
        <div class="number">02 — PROGRAMMING</div>
        <h3>C++</h3>
        <p>Completed programming fundamentals and core concepts.</p>
      </div>

      <div class="skill reveal">
        <div class="number">03 — PROGRAMMING</div>
        <h3>Python</h3>
        <p>Completed Python fundamentals and programming basics.</p>
      </div>

      <div class="skill reveal">
        <div class="number">04 — DATABASE</div>
        <h3>Database Concepts</h3>
        <p>SQL and relational database fundamentals.</p>
      </div>

      <div class="skill reveal">
        <div class="number">05 — SECURITY</div>
        <h3>Cybersecurity</h3>
        <p>Learning cybersecurity principles and digital security.</p>
      </div>

      <div class="skill reveal">
        <div class="number">06 — TOOLS</div>
        <h3>Development Tools</h3>
        <p>Git, GitHub, VS Code and software development workflows.</p>
      </div>

    </div>
  </div>
</section>

<!-- EDUCATION & CERTIFICATION -->

<section id="journey">
  <div class="container">

    <div class="section-top reveal">
      <div>
        <div class="section-label">04 / EDUCATION & ACHIEVEMENTS</div>
        <h2 class="section-title">My learning<br><span>journey.</span></h2>
      </div>
      <div class="section-note">KNOWLEDGE NEVER STOPS</div>
    </div>

    <div class="timeline">

      <div class="timeline-item reveal">
        <div class="timeline-date">CURRENT EDUCATION</div>
        <h3>BS Information Technology — Third Year</h3>
        <p>
          University of Sindh. Developing knowledge in information
          technology, programming, databases and computer systems.
        </p>
      </div>

      <div class="timeline-item reveal">
        <div class="timeline-date">PROGRAMMING FOUNDATIONS</div>
        <h3>C++ & Python Fundamentals</h3>
        <p>
          Completed the fundamentals of C++ and Python,
          strengthening programming knowledge and logical thinking.
        </p>
      </div>

      <div class="timeline-item reveal">
        <div class="timeline-date">CERTIFICATION / ACHIEVEMENT</div>
        <h3>Junior Cybersecurity Analyst</h3>
        <p>
          Earned the Junior Cybersecurity Analyst badge
          from Cisco Networking Academy.
        </p>
      </div>

      <div class="timeline-item reveal">
        <div class="timeline-date">PROFESSIONAL DEVELOPMENT</div>
        <h3>Full Stack Web Development Internship</h3>
        <p>
          Currently gaining practical experience at
          Technify Software House.
        </p>
      </div>

    </div>
  </div>
</section>

<!-- FUTURE GOAL -->

<section>
  <div class="container">
    <div class="goal reveal">

      <div class="section-label">05 / MY FUTURE DIRECTION</div>

      <h2>My next chapter is in <strong>Cybersecurity.</strong></h2>

      <p>
        My long-term goal is to become a skilled cybersecurity
        professional. I want to combine my development knowledge
        with security expertise to understand, build and protect
        digital systems.
      </p>

    </div>
  </div>
</section>

<!-- CONTACT -->

<section id="contact" class="contact-section">
  <div class="container reveal">

    <div class="section-label">06 / LET'S CONNECT</div>

    <h2 class="section-title">
      Let's build<br>
      <span>something meaningful.</span>
    </h2>

    <p>
      Interested in technology, development and cybersecurity?
      Let's connect, exchange ideas and grow together.
    </p>

    <div class="contact-links">

      <a href="https://github.com/tahagahothi118-sketch"
         target="_blank" rel="noopener noreferrer">
        GITHUB ↗
      </a>

      <a href="https://www.linkedin.com/"
         target="_blank" rel="noopener noreferrer">
        LINKEDIN ↗
      </a>

      <a href="mailto:YOUR_EMAIL@example.com">
        EMAIL ↗
      </a>

    </div>

  </div>
</section>

</main>

<footer>
  <div class="container footer-inner">
    <span>© <span id="year"></span> <strong>GHULAM SHABIR.</strong></span>
    <span>DESIGNED WITH PURPOSE. BUILT WITH CODE.</span>
    <span>PAKISTAN.</span>
  </div>
</footer>

<script>

// Mobile menu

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

// Scroll reveal

const observer = new IntersectionObserver((entries) => {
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

// Automatic year

document.getElementById("year").textContent =
  new Date().getFullYear();

</script>

</body>
</html>
