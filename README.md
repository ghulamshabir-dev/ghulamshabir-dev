
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ghulam Shabir | Personal Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">

<style>
:root {
  --bg: #080b0a;
  --card: #111715;
  --green: #baff4a;
  --white: #f4f5f0;
  --muted: #909b93;
  --line: #28312b;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--white);
  font-family: 'Space Grotesk', sans-serif;
  overflow-x: hidden;
}

a {
  color: inherit;
  text-decoration: none;
}

.container {
  width: 88%;
  max-width: 1250px;
  margin: auto;
}

/* BACKGROUND */

.glow {
  position: fixed;
  width: 350px;
  height: 350px;
  background: var(--green);
  filter: blur(150px);
  opacity: .10;
  right: -120px;
  top: 20%;
  z-index: -1;
  pointer-events: none;
  animation: glowMove 8s infinite alternate;
}

@keyframes glowMove {
  to { transform: translate(-150px,120px); }
}

/* NAVBAR */

nav {
  height: 85px;
  border-bottom: 1px solid var(--line);
  background: rgba(8,11,10,.9);
  backdrop-filter: blur(15px);
  position: sticky;
  top: 0;
  z-index: 100;
}

.nav {
  height: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 28px;
  font-weight: 700;
}

.logo span { color: var(-green); }

.nav-links {
  display: flex;
  list-style: none;
  gap: 30px;
}

.nav-links a {
  color: var(--muted);
  font-family: 'DM Mono', monospace;
  font-size: 11px;
  transition: .3s;
}

.nav-links a:hover { color: var(--green); }

.nav-cta {
  padding: 13px 20px;
  background: var(--green);
  color: #10160d;
  font-weight: 700;
  font-size: 12px;
}

/* HERO */

.hero {
  padding: 115px 0;
  min-height: 780px;
  display: flex;
  align-items: center;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.3fr .7fr;
  gap: 75px;
  align-items: center;
}

.label {
  font-family: 'DM Mono', monospace;
  color: var(--green);
  font-size: 12px;
  letter-spacing: 2px;
}

.availability {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  padding: 12px 17px;
  border: 1px solid var(--line);
  border-radius: 30px;
  margin-bottom: 40px;
  color: var(--muted);
  font-size: 11px;
}

.dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--green);
  box-shadow: 0 0 15px var(--green);
}

.hero h1 {
  font-size: clamp(65px,9vw,115px);
  line-height: .95;
  letter-spacing: -8px;
  font-weight: 700;
}

.hero h1 span { color: var(--green); }

.hero h2 {
  font-size: 23px;
  margin-top: 30px;
  font-weight: 500;
  color: #dce2dc;
}

.hero h2 strong { color: var(--green); }

.hero p.description {
  margin-top: 20px;
  font-size: 16px;
  color: var(--muted);
  line-height: 1.9;
  max-width: 580px;
}

.buttons {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  margin-top: 35px;
}

.btn {
  padding: 17px 24px;
  font-size: 12px;
  font-weight: 700;
  transition: .3s;
}

.btn-green {
  background: var(--green);
  color: #11170d;
}

.btn-outline {
  border: 1px solid var(--line);
}

.btn:hover {
  transform: translateY(-5px);
}

/* FLOATING PROFILE */

.profile {
  background: linear-gradient(145deg,#1b2921,#101613);
  border: 1px solid #526c43;
  min-height: 440px;
  padding: 30px;
  border-radius: 10px;
  position: relative;
  animation: float 5s ease-in-out infinite;
  overflow: hidden;
}

@keyframes float {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-18px); }
}

.profile::before {
  content: "GS";
  position: absolute;
  font-size: 230px;
  font-weight: 700;
  color: rgba(186,255,74,.07);
  right: -20px;
  top: 100px;
}

.profile-top {
  font-family: 'DM Mono', monospace;
  font-size: 11px;
  color: var(--green);
}

.initials {
  font-size: 145px;
  font-weight: 700;
  color: var(--green);
  margin-top: 75px;
  letter-spacing: -12px;
}

.profile h3 {
  font-size: 24px;
  margin-top: 35px;
}

.profile p {
  font-family: 'DM Mono', monospace;
  color: var(--muted);
  font-size: 11px;
  margin-top: 10px;
}

.float-tag {
  position: absolute;
  background: var(--green);
  color: #10160d;
  padding: 13px 17px;
  font-size: 11px;
  font-weight: 700;
  border-radius: 5px;
  animation: tagFloat 4s ease-in-out infinite;
}

.tag1 { top: 65px; right: -20px; }
.tag2 { bottom: 50px; left: -20px; animation-delay: 1s; }

@keyframes tagFloat {
  50% { transform: translateY(-15px); }
}

/* SECTIONS */

section.content {
  padding: 110px 0;
  border-top: 1px solid var(--line);
}

.section-heading {
  margin-bottom: 60px;
}

.section-heading h2 {
  font-size: clamp(45px,6vw,75px);
  letter-spacing: -4px;
  margin-top: 15px;
}

.section-heading h2 span { color: var(--green); }

/* ABOUT */

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
}

.about-text {
  font-size: 19px;
  color: #aeb9b0;
  line-height: 2;
}

.about-text strong { color: var(--green); }

.details {
  border-top: 1px solid var(--line);
}

.detail {
  padding: 19px 0;
  display: flex;
  justify-content: space-between;
  gap: 20px;
  border-bottom: 1px solid var(--line);
}

.detail span:first-child {
  color: var(--muted);
  font-family: 'DM Mono', monospace;
  font-size: 11px;
}

.detail span:last-child {
  font-size: 13px;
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
  padding: 35px;
  background: var(--card);
  border: 1px solid var(--line);
  transition: .3s;
}

.experience-card:hover {
  border-color: var(--green);
  transform: translateY(-8px);
}

.experience-card small {
  color: var(--green);
  font-family: 'DM Mono', monospace;
}

.experience-card h3 {
  font-size: 27px;
  margin: 30px 0 15px;
}

.experience-card p {
  color: var(--muted);
  font-size: 15px;
  line-height: 1.9;
}

/* SKILLS */

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 17px;
}

.skill {
  padding: 30px;
  background: var(--card);
  border: 1px solid var(--line);
  transition: .3s;
}

.skill:hover {
  border-color: var(--green);
  transform: translateY(-4px);
}

.skill small {
  color: var(-green);
  font-family: 'DM Mono', monospace;
}

.skill h3 {
  font-size: 24px;
  margin: 28px 0 12px;
}

.skill p {
  color: var(--muted);
  font-size: 14px;
  line-height: 1.8;
}

/* EDUCATION */

.timeline {
  border-left: 1px solid var(--green);
  margin-left: 10px;
}

.timeline-item {
  padding: 0 0 50px 35px;
  position: relative;
}

.timeline-item::before {
  content: "";
  position: absolute;
  left: -6px;
  top: 5px;
  width: 11px;
  height: 11px;
  border-radius: 50%;
  background: var(--green);
  box-shadow: 0 0 15px var(--green);
}

.timeline-item small {
  color: var(--green);
  font-family: 'DM Mono', monospace;
}

.timeline-item h3 {
  font-size: 24px;
  margin: 15px 0;
}

.timeline-item p {
  color: var(--muted);
  line-height: 1.8;
  font-size: 15px;
}

/* FUTURE */

.future {
  background: var(--green);
  color: #10170c;
  padding: 75px;
  border-radius: 10px;
}

.future small {
  font-family: 'DM Mono', monospace;
}

.future h2 {
  font-size: clamp(40px,6vw,75px);
  letter-spacing: -4px;
  line-height: 1.1;
  margin-top: 25px;
}

.future p {
  margin-top: 25px;
  font-size: 17px;
  line-height: 1.9;
  max-width: 700px;
}

/* CONTACT */

.contact {
  text-align: center;
}

.contact h2 {
  font-size: clamp(50px,8vw,100px);
  letter-spacing: -6px;
  line-height: 1.05;
  margin-top: 25px;
}

.contact h2 span { color: var(--green); }

.contact p {
  color: var(--muted);
  font-size: 16px;
  max-width: 600px;
  line-height: 1.9;
  margin: 25px auto;
}

.socials {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 35px;
}

.socials a {
  padding: 17px 24px;
  border: 1px solid var(--line);
  font-family: 'DM Mono', monospace;
  font-size: 12px;
  transition: .3s;
}

.socials a:hover {
  background: var(--green);
  color: #10170c;
  border-color: var(--green);
}

/* FOOTER */

footer {
  border-top: 1px solid var(--line);
  padding: 30px 0;
}

.footer {
  display: flex;
  justify-content: space-between;
  gap: 15px;
  color: var(--muted);
  font-family: 'DM Mono', monospace;
  font-size: 11px;
}

footer strong { color: var(--green); }

/* REVEAL */

.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: .8s;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* MOBILE */

.menu {
  display: none;
  background: none;
  border: none;
  color: white;
  font-size: 27px;
}

@media(max-width:850px) {
  .hero-grid { grid-template-columns: 1fr; }
  .profile { max-width: 430px; margin: auto; width: 100%; }
  .about-grid { grid-template-columns: 1fr; gap: 40px; }
  .nav-links {
    display: none;
    position: absolute;
    top: 85px;
    left: 0;
    background: #101613;
    width: 100%;
    padding: 30px 6%;
    flex-direction: column;
  }
  .nav-links.active { display: flex; }
  .menu { display: block; }
  .nav-cta { display: none; }
}

@media(max-width:550px) {
  .hero h1 { font-size: 65px; letter-spacing: -5px; }
  .skills-grid,.experience-grid { grid-template-columns: 1fr; }
  .future { padding: 35px 25px; }
  .contact h2 { letter-spacing: -3px; }
  .footer { flex-direction: column; }
}

@media(prefers-reduced-motion:reduce) {
  *,*::before,*::after {
    animation: none !important;
    transition: none !important;
  }
  .reveal { opacity: 1; transform: none; }
}
</style>
</head>

<body>

<div class="glow"></div>

<nav>
  <div class="container nav">
    <a href="#" class="logo">GS<span>.</span></a>

    <ul class="nav-links" id="links">
      <li><a href="#about">ABOUT</a></li>
      <li><a href="#experience">EXPERIENCE</a></li>
      <li><a href="#skills">SKILLS</a></li>
      <li><a href="#education">EDUCATION</a></li>
      <li><a href="#contact">CONTACT</a></li>
    <li><a href="#contact">cybersebadgecurity junior analyst</a></li></ul> 

    <a href="#contact" class="nav-cta">LET'S CONNECT ↗</a>
    <button class="menu" id="menuBtn" aria-label="Toggle menu">☰</button>
  </div>
</nav>

<main>

<!-- HERO -->

<section class="hero" style="border:0">
  <div class="container hero-grid">

    <div class="reveal">
      <div class="availability">
        <span class="dot"></span>
        CURRENTLY INTERNING AT TECHNIFY
      </div>

      <h1>GHULAM<br><span>SHABIR.</span></h1>

      <h2>Full Stack Developer <strong>Intern</strong> & IT Student</h2>

      <p class="description">
        Building digital experiences, exploring software development
        and developing a strong foundation in cybersecurity.
        Learning through education, professional experience
        and real-world projects.
      </p>

      <div class="buttons">
        <a href="#experience" class="btn btn-green">EXPLORE MY JOURNEY ↗</a>
        <a href="#contact" class="btn btn-outline">CONTACT ME</a>
      </div>
    </div>

    <div class="profile-area reveal">
      <div class="profile">
        <div class="profile-top">PERSONAL PROFILE / GS-001</div>
        <div class="initials">GS.</div>
        <h3>Ghulam Shabir</h3>
        <p>DEVELOPER · LEARNER · FUTURE SECURITY PROFESSIONAL</p>
      </div>

      <div class="float-tag tag1">FULL STACK</div>
      <div class="float-tag tag2">CYBERSECURITY</div>
    </div>

  </div>
</section>

<!-- ABOUT -->

<section class="content">
  <div class="container">

    <div class="section-heading reveal">
      <div class="label">01 / ABOUT ME</div>
      <h2>MY STORY. <span>MY DIRECTION.</span></h2>
    </div>

    <div class="about-grid">
      <div class="about-text reveal">
        I am <strong>Ghulam Shabir</strong>, a third-year
        BS Information Technology student at the University
        of Sindh.

        <br><br>

        I have completed C++ and Python fundamentals and am
        currently gaining professional experience as a Full Stack
        Web Developer Intern at Technify Software House.

        <br><br>

        I also have one year of computer subject teaching
        experience and have earned the Junior Cybersecurity
        Analyst badge from Cisco Networking Academy.
      </div>

      <div class="details reveal">
        <div class="detail"><span>EDUCATION</span><span>BS Information Technology</span></div>
        <div class="detail"><span>YEAR</span><span>Third Year</span></div>
        <div class="detail"><span>UNIVERSITY</span><span>University of Sindh</span></div>
        <div class="detail"><span>INTERNSHIP</span><span>Technify Software House</span></div>
        <div class="detail"><span>TEACHING</span><span>1 Year Experience</span></div>
        <div class="detail"><span>CAREER GOAL</span><span>Cybersecurity</span></div>
      </div>
    </div>

  </div>
</section>

<!-- EXPERIENCE -->

<section class="content" id="experience">
  <div class="container">

    <div class="section-heading reveal">
      <div class="label">02 / EXPERIENCE</div>
      <h2>REAL EXPERIENCE. <span>REAL GROWTH.</span></h2>
    </div>

    <div class="experience-grid">

      <div class="experience-card reveal">
        <small>01 / CURRENT INTERNSHIP</small>
        <h3>Full Stack Web Developer Intern</h3>
        <p>
          Currently serving an internship at Technify Software House.
          Developing practical web development skills, learning
          professional workflows and gaining software industry exposure.
        </p>
      </div>

      <div class="experience-card reveal">
        <small>02 / TEACHING EXPERIENCE</small>
        <h3>Computer Subject Teacher</h3>
        <p>
          One year of teaching experience in computer subjects
          at school level. Explaining computer fundamentals
          and helping students develop technical knowledge.
        </p>
      </div>

    </div>
  </div>
</section>

<!-- SKILLS -->

<section class="content" id="skills">
  <div class="container">

    <div class="section-heading reveal">
      <div class="label">03 / TECHNICAL TOOLKIT</div>
      <h2>MY <span>SKILLS.</span></h2>
    </div>

    <div class="skills-grid">

      <div class="skill reveal">
        <small>01 / FRONTEND</small>
        <h3>Web Development</h3>
        <p>HTML, CSS, JavaScript and responsive website development.</p>
      </div>

      <div class="skill reveal">
        <small>02 / LANGUAGE</small>
        <h3>C++</h3>
        <p>Completed programming fundamentals and core concepts.</p>
      </div>

      <div class="skill reveal">
        <small>03 / LANGUAGE</small>
        <h3>Python</h3>
        <p>Completed Python fundamentals and programming basics.</p>
      </div>

      <div class="skill reveal">
        <small>04 / DATABASE</small>
        <h3>SQL</h3>
        <p>Database fundamentals and relational data concepts.</p>
      </div>

      <div class="skill reveal">
        <small>05 / SECURITY</small>
        <h3>Cybersecurity</h3>
        <p>Cybersecurity foundations and ongoing security learning.</p>
      </div>

      <div class="skill reveal">
        <small>06 / TOOLS</small>
        <h3>Git & GitHub</h3>
        <p>Version control and collaborative development tools.</p>
      </div>

    </div>
  </div>
</section>

<!-- EDUCATION -->

<section class="content" id="education">
  <div class="container">

    <div class="section-heading reveal">
      <div class="label">04 / EDUCATION & CERTIFICATION</div>
      <h2>THE <span>JOURNEY.</span></h2>
    </div>

    <div class="timeline">

      <div class="timeline-item reveal">
        <small>ACADEMIC JOURNEY</small>
        <h3>Third Year — BS Information Technology</h3>
        <p>University of Sindh. Continuing my studies in Information Technology.</p>
      </div>

      <div class="timeline-item reveal">
        <small>PROGRAMMING FOUNDATIONS</small>
        <h3>C++ & Python Fundamentals</h3>
        <p>Completed the fundamentals of both programming languages.</p>
      </div>

      <div class="timeline-item reveal">
        <small>CISCO NETWORKING ACADEMY</small>
        <h3>Junior Cybersecurity Analyst Badge</h3>
        <p>Earned a cybersecurity learning badge through Cisco Networking Academy.</p>
      </div>

      <div class="timeline-item reveal">
        <small>PROFESSIONAL DEVELOPMENT</small>
        <h3>Technify Software House Internship</h3>
        <p>Currently gaining practical experience in full stack web development.</p>
      </div>

    </div>
  </div>
</section>

<!-- FUTURE -->

<section class="content">
  <div class="container">
    <div class="future reveal">
      <small>05 / MY FUTURE VISION</small>
      <h2>BUILDING TODAY.<br>SECURING TOMORROW.</h2>
      <p>
        My long-term ambition is to become a cybersecurity professional.
        I want to combine my software development knowledge with
        cybersecurity expertise to build and protect digital systems.
      </p>
    </div>
  </div>
</section>

<!-- CONTACT -->

<section class="content contact" id="contact">
  <div class="container reveal">

    <div class="label">06 / CONTACT</div>
    <h2>LET'S MAKE<br><span>IT HAPPEN.</span></h2>

    <p>
      Always interested in connecting with developers,
      technology enthusiasts and people who love learning.
      Let's share ideas and grow together.
    </p>

    <div class="socials">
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
  <div class="container footer">
    <span>© <strong>GHULAM SHABIR</strong> <span id="year"></span></span>
    <span>BUILT WITH PASSION & CODE.</span>
    <span>PAKISTAN</span>
  </div>
</footer>

<script>
const menuBtn = document.getElementById("menuBtn");
const links = document.getElementById("links");

menuBtn.addEventListener("click", () => {
  links.classList.toggle("active");
  menuBtn.textContent = links.classList.contains("active") ? "×" : "☰";
});

document.querySelectorAll(".nav-links a").forEach(link => {
  link.addEventListener("click", () => {
    links.classList.remove("active");
    menuBtn.textContent = "☰";
  });
});

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("visible");
      observer.unobserve(entry.target);
    }
  });
}, {threshold: 0.12});

document.querySelectorAll(".reveal").forEach(item => {
  observer.observe(item);
});

document.getElementById("year").textContent =
  new Date().getFullYear();
</script>

</body>
</html>
