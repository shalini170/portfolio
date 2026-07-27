# Ex01 Portfolio
## Date: 27/07/2026

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Your Name — Software Developer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="styles.css">
</head>
<body>

<!-- ============ NAV ============ -->
<header class="nav">
  <div class="nav-inner">
    <a href="#top" class="nav-logo">Shalini<span class="dot">.</span>dev</a>
    <nav class="nav-links">
      <a href="#skills">Skills</a>
      <a href="#experience">Experience</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main id="top">

  <!-- ============ HERO ============ -->
  <section class="hero">
    <div class="hero-text">
      <p class="eyebrow">// software developer</p>
      <h1>Hi, I'm <span class="accent">Shalini Venkatesulu</span>.</h1>
      <p class="hero-sub">
        I build reliable, well-tested software — from backend services to
        the interfaces people actually touch. Currently based in
        <strong>Your City</strong>, open to <strong>full-time / freelance</strong> work.
      </p>
      <div class="hero-actions">
        <a href="#projects" class="btn btn-primary">View projects</a>
        <a href="#contact" class="btn btn-ghost">Get in touch</a>
      </div>
    </div>

    <div class="hero-photo">
      <!--
        REPLACE THIS: put your photo file (e.g. photo.jpg) in the same
        folder as this HTML file, then change the src below to its filename.
        If the image fails to load, initials show instead automatically.
      -->
      <img src="photo.jpeg" alt="Your Name"
           onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
      <div class="photo-fallback" style="display:none;">YN</div>
    </div>
  </section>

  <!-- ============ SKILLS ============ -->
  <section id="skills" class="section">
    <p class="section-label">01 · Skills</p>
    <h2>What I work with</h2>

    <div class="skills-grid">
      <div class="skill-card">
        <p class="skill-import">import { Languages }</p>
        <ul>
          <li>JavaScript / TypeScript</li>
          <li>Python</li>
          <li>Java</li>
          <li>SQL</li>
        </ul>
      </div>

      <div class="skill-card">
        <p class="skill-import">import { Frameworks }</p>
        <ul>
          <li>React / Next.js</li>
          <li>Node.js / Express</li>
          <li>Django</li>
          <li>Tailwind CSS</li>
        </ul>
      </div>

      <div class="skill-card">
        <p class="skill-import">import { Tools }</p>
        <ul>
          <li>Git / GitHub</li>
          <li>Docker</li>
          <li>PostgreSQL / MongoDB</li>
          <li>AWS / Vercel</li>
        </ul>
      </div>

      <div class="skill-card">
        <p class="skill-import">import { Practices }</p>
        <ul>
          <li>REST & GraphQL APIs</li>
          <li>Testing (Jest, Pytest)</li>
          <li>CI/CD pipelines</li>
          <li>Agile / Scrum</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- ============ EXPERIENCE (build log) ============ -->
  <section id="experience" class="section">
    <p class="section-label">02 · Experience</p>
    <h2>Build log</h2>

    <div class="log">
      <div class="log-entry">
        <span class="log-version">v3.0</span>
        <div class="log-body">
          <div class="log-head">
            <h3>Software Developer — Company Name</h3>
            <span class="log-date">2024 — Present</span>
          </div>
          <p>Short description of your role and impact. Mention a real
             metric or outcome if you can, e.g. "cut API response time by 40%".</p>
        </div>
      </div>

      <div class="log-entry">
        <span class="log-version">v2.0</span>
        <div class="log-body">
          <div class="log-head">
            <h3>Junior Developer — Previous Company</h3>
            <span class="log-date">2022 — 2024</span>
          </div>
          <p>Short description of what you did and learned here.</p>
        </div>
      </div>

      <div class="log-entry">
        <span class="log-version">v1.0</span>
        <div class="log-body">
          <div class="log-head">
            <h3>B.Tech / B.Sc. — Your University</h3>
            <span class="log-date">2018 — 2022</span>
          </div>
          <p>Degree, relevant coursework, or a notable academic project.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ PROJECTS ============ -->
  <section id="projects" class="section">
    <p class="section-label">03 · Projects</p>
    <h2>Selected work</h2>

    <div class="projects-grid">
      <article class="project-card">
        <h3>Project One</h3>
        <p>One or two sentences on what it does and why it's interesting.</p>
        <div class="tags">
          <span>React</span><span>Node.js</span><span>MongoDB</span>
        </div>
        <div class="project-links">
          <a href="#">Live demo →</a>
          <a href="#">Source →</a>
        </div>
      </article>

      <article class="project-card">
        <h3>Project Two</h3>
        <p>One or two sentences on what it does and why it's interesting.</p>
        <div class="tags">
          <span>Python</span><span>Django</span><span>PostgreSQL</span>
        </div>
        <div class="project-links">
          <a href="#">Live demo →</a>
          <a href="#">Source →</a>
        </div>
      </article>

      <article class="project-card">
        <h3>Project Three</h3>
        <p>One or two sentences on what it does and why it's interesting.</p>
        <div class="tags">
          <span>TypeScript</span><span>Next.js</span><span>AWS</span>
        </div>
        <div class="project-links">
          <a href="#">Live demo →</a>
          <a href="#">Source →</a>
        </div>
      </article>
    </div>
  </section>

  <!-- ============ CONTACT ============ -->
  <section id="contact" class="section contact">
    <p class="section-label">04 · Contact</p>
    <h2>Let's talk</h2>
    <p class="contact-sub">
      The best way to reach me is email — I usually reply within a day or two.
    </p>

    <div class="contact-terminal">
      <span class="prompt">~$</span>
      <a href="mailto:youremail@example.com">open mailto:youremail@example.com</a>
    </div>

    <div class="social-links">
      <a href="#">GitHub</a>
      <a href="#">LinkedIn</a>
      <a href="#">Resume (PDF)</a>
    </div>
  </section>

</main>

<!-- ============ STATUS BAR FOOTER ============ -->
<footer class="statusbar">
  <span class="status-item status-live">● open to work</span>
  <span class="status-item">Your City, Country</span>
  <span class="status-item">UTF-8</span>
  <span class="status-item">© <span id="year"></span> Your Name</span>
</footer>

<script>
  document.getElementById('year').textContent = new Date().getFullYear();
</script>

</body>
</html>
css
/* ===================================================================
   Tokens
=================================================================== */
:root {
  --paper: #FBFAF7;
  --panel: #FFFFFF;
  --ink: #14171A;
  --slate: #5B6470;
  --line: #E4E1D9;
  --accent: #3457D5;
  --accent-soft: #EDF0FC;
  --highlight: #E8A33D;

  --font-display: 'IBM Plex Mono', monospace;
  --font-body: 'Inter', sans-serif;

  --maxw: 1040px;
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font-family: var(--font-body);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

a {
  color: inherit;
  text-decoration: none;
}

ul { margin: 0; padding: 0; list-style: none; }

h1, h2, h3 {
  font-family: var(--font-display);
  line-height: 1.15;
  margin: 0;
}

:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
}

/* ===================================================================
   Nav
=================================================================== */
.nav {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(251, 250, 247, 0.85);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--line);
}

.nav-inner {
  max-width: var(--maxw);
  margin: 0 auto;
  padding: 18px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav-logo {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 1rem;
}

.nav-logo .dot { color: var(--accent); }

.nav-links {
  display: flex;
  gap: 28px;
  font-size: 0.9rem;
}

.nav-links a {
  color: var(--slate);
  transition: color 0.15s ease;
}

.nav-links a:hover { color: var(--ink); }

/* ===================================================================
   Hero
=================================================================== */
.hero {
  max-width: var(--maxw);
  margin: 0 auto;
  padding: 96px 24px 80px;
  display: grid;
  grid-template-columns: 1.3fr 0.7fr;
  gap: 48px;
  align-items: center;
}

.eyebrow {
  font-family: var(--font-display);
  color: var(--accent);
  font-size: 0.85rem;
  margin: 0 0 16px;
  letter-spacing: 0.02em;
}

.hero-text h1 {
  font-size: clamp(2.2rem, 5vw, 3.4rem);
  font-weight: 700;
  margin-bottom: 20px;
}

.accent { color: var(--accent); }

.hero-sub {
  color: var(--slate);
  font-size: 1.05rem;
  max-width: 46ch;
  margin: 0 0 32px;
}

.hero-sub strong { color: var(--ink); }

.hero-actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

.btn {
  font-family: var(--font-display);
  font-size: 0.9rem;
  padding: 12px 22px;
  border-radius: 6px;
  border: 1px solid transparent;
  transition: transform 0.15s ease, background 0.15s ease, border-color 0.15s ease;
  display: inline-block;
}

.btn-primary {
  background: var(--ink);
  color: var(--paper);
}

.btn-primary:hover { transform: translateY(-2px); }

.btn-ghost {
  border-color: var(--line);
  color: var(--ink);
}

.btn-ghost:hover { border-color: var(--ink); }

.hero-photo {
  width: 100%;
  aspect-ratio: 1 / 1;
  border-radius: 16px;
  overflow: hidden;
  background: var(--accent-soft);
  border: 1px solid var(--line);
  position: relative;
}

.hero-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.photo-fallback {
  width: 100%;
  height: 100%;
  align-items: center;
  justify-content: center;
  font-family: var(--font-display);
  font-size: 3rem;
  font-weight: 700;
  color: var(--accent);
}

/* ===================================================================
   Sections (shared)
=================================================================== */
.section {
  max-width: var(--maxw);
  margin: 0 auto;
  padding: 72px 24px;
  border-top: 1px solid var(--line);
}

.section-label {
  font-family: var(--font-display);
  color: var(--accent);
  font-size: 0.85rem;
  margin: 0 0 8px;
}

.section h2 {
  font-size: clamp(1.6rem, 3vw, 2.2rem);
  margin-bottom: 40px;
}

/* ===================================================================
   Skills
=================================================================== */
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

.skill-card {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 22px;
}

.skill-import {
  font-family: var(--font-display);
  font-size: 0.85rem;
  color: var(--accent);
  margin: 0 0 14px;
}

.skill-card li {
  padding: 5px 0;
  color: var(--ink);
  font-size: 0.95rem;
}

/* ===================================================================
   Experience — build log
=================================================================== */
.log {
  position: relative;
  padding-left: 8px;
}

.log-entry {
  display: grid;
  grid-template-columns: 70px 1fr;
  gap: 24px;
  padding: 24px 0;
  border-bottom: 1px solid var(--line);
}

.log-entry:last-child { border-bottom: none; }

.log-version {
  font-family: var(--font-display);
  font-weight: 600;
  color: var(--accent);
  background: var(--accent-soft);
  border-radius: 6px;
  height: fit-content;
  padding: 4px 8px;
  font-size: 0.8rem;
  text-align: center;
}

.log-head {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 8px;
}

.log-head h3 {
  font-family: var(--font-body);
  font-weight: 600;
  font-size: 1.05rem;
}

.log-date {
  font-family: var(--font-display);
  font-size: 0.8rem;
  color: var(--slate);
}

.log-body p {
  color: var(--slate);
  margin: 0;
}

/* ===================================================================
   Projects
=================================================================== */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
}

.project-card {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.project-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 24px rgba(20, 23, 26, 0.06);
}

.project-card h3 {
  font-family: var(--font-body);
  font-size: 1.15rem;
  font-weight: 600;
}

.project-card p {
  color: var(--slate);
  margin: 0;
  font-size: 0.95rem;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tags span {
  font-family: var(--font-display);
  font-size: 0.75rem;
  background: var(--accent-soft);
  color: var(--accent);
  padding: 4px 10px;
  border-radius: 20px;
}

.project-links {
  display: flex;
  gap: 18px;
  margin-top: auto;
  padding-top: 8px;
}

.project-links a {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--ink);
  border-bottom: 1px solid var(--ink);
}

/* ===================================================================
   Contact
=================================================================== */
.contact-sub {
  color: var(--slate);
  max-width: 50ch;
  margin: -24px 0 32px;
}

.contact-terminal {
  background: var(--ink);
  color: #EDEEF0;
  font-family: var(--font-display);
  border-radius: 10px;
  padding: 18px 22px;
  display: flex;
  gap: 12px;
  align-items: center;
  font-size: 0.95rem;
  margin-bottom: 28px;
}

.contact-terminal .prompt { color: var(--highlight); }

.contact-terminal a { border-bottom: 1px solid rgba(237, 238, 240, 0.4); }

.contact-terminal a:hover { border-color: #EDEEF0; }

.social-links {
  display: flex;
  gap: 24px;
}

.social-links a {
  font-family: var(--font-display);
  font-size: 0.9rem;
  color: var(--slate);
  border-bottom: 1px solid transparent;
  transition: color 0.15s ease, border-color 0.15s ease;
}

.social-links a:hover {
  color: var(--ink);
  border-color: var(--ink);
}

/* ===================================================================
   Status bar footer
=================================================================== */
.statusbar {
  background: var(--ink);
  color: #C7CBD1;
  font-family: var(--font-display);
  font-size: 0.78rem;
  display: flex;
  gap: 28px;
  flex-wrap: wrap;
  padding: 12px 24px;
  justify-content: center;
}

.status-live { color: #6FCF97; }

/* ===================================================================
   Responsive
=================================================================== */
@media (max-width: 720px) {
  .hero {
    grid-template-columns: 1fr;
    padding-top: 64px;
  }

  .hero-photo {
    max-width: 220px;
    margin: 0 auto;
    order: -1;
  }

  .nav-links { gap: 16px; }

  .log-entry {
    grid-template-columns: 1fr;
  }

  .log-version { width: fit-content; }
}

@media (prefers-reduced-motion: reduce) {
  * { transition: none !important; scroll-behavior: auto !important; }
}
```


## OUTPUT
![alt text](<webexp/Screenshot 2026-07-27 103652.png>)

## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
