<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Navaneeth B | Full Stack Developer (MERN)</title>
<style>
  :root {
    --bg-dark: #0f2027;
    --bg-mid: #203a43;
    --bg-light: #2c5364;
    --accent: #36bcf7;
    --accent-2: #2ecc71;
    --text: #e8f1f5;
    --muted: #a9c3cf;
    --card: rgba(255, 255, 255, 0.06);
    --border: rgba(54, 188, 247, 0.25);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    color: var(--text);
    line-height: 1.6;
    /* Body background. To use a photo instead, replace the gradient with:
       background: linear-gradient(rgba(15,32,39,0.85), rgba(44,83,100,0.85)), url("your-image.jpg") center/cover fixed; */
    background: linear-gradient(135deg, var(--bg-dark) 0%, var(--bg-mid) 50%, var(--bg-light) 100%) fixed;
    min-height: 100vh;
  }

  .container { max-width: 1040px; margin: 0 auto; padding: 0 20px; }

  /* Header */
  header {
    text-align: center;
    padding: 90px 20px 60px;
    animation: fadeUp 0.9s ease both;
  }
  header h1 {
    font-size: clamp(2.4rem, 6vw, 3.6rem);
    font-weight: 700;
    letter-spacing: 1px;
  }
  header .role {
    margin-top: 10px;
    font-size: clamp(1rem, 2.5vw, 1.25rem);
    color: var(--accent);
    font-weight: 500;
  }
  header .tagline {
    margin-top: 18px;
    color: var(--muted);
    font-style: italic;
  }
  .badges {
    margin-top: 28px;
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    justify-content: center;
  }
  .badge {
    display: inline-block;
    padding: 8px 16px;
    border-radius: 999px;
    border: 1px solid var(--border);
    background: var(--card);
    color: var(--text);
    text-decoration: none;
    font-size: 0.9rem;
    transition: transform 0.2s ease, background 0.2s ease;
  }
  .badge:hover { transform: translateY(-3px); background: rgba(54, 188, 247, 0.18); }
  .badge.open { border-color: var(--accent-2); color: var(--accent-2); }

  /* Sections */
  section {
    padding: 56px 0;
    animation: fadeUp 0.8s ease both;
  }
  section + section { border-top: 1px solid rgba(255,255,255,0.08); }

  h2 {
    font-size: 1.7rem;
    margin-bottom: 24px;
    display: flex;
    align-items: center;
    gap: 12px;
  }
  h2::after {
    content: "";
    flex: 1;
    height: 2px;
    background: linear-gradient(90deg, var(--accent), transparent);
    border-radius: 2px;
  }

  p.lead { color: var(--muted); margin-bottom: 14px; }
  p.lead strong, li strong { color: var(--text); }

  /* Cards */
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 20px;
  }
  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 22px;
    backdrop-filter: blur(6px);
    transition: transform 0.25s ease, box-shadow 0.25s ease;
  }
  .card:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 30px rgba(0,0,0,0.35);
  }
  .card h3 { font-size: 1.15rem; margin-bottom: 4px; }
  .card .sub { color: var(--accent); font-size: 0.9rem; margin-bottom: 4px; }
  .card .stack { color: var(--muted); font-size: 0.85rem; margin-bottom: 12px; }
  .card ul { padding-left: 18px; color: var(--muted); font-size: 0.95rem; }
  .card li { margin-bottom: 6px; }

  /* Strength table */
  .strengths { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 16px; }
  .strength {
    background: var(--card);
    border-left: 3px solid var(--accent);
    border-radius: 10px;
    padding: 16px 18px;
  }
  .strength h4 { margin-bottom: 4px; font-size: 1rem; }
  .strength p { color: var(--muted); font-size: 0.92rem; }

  /* Skills */
  .skill-group { margin-bottom: 22px; }
  .skill-group h4 { color: var(--accent); margin-bottom: 10px; font-size: 1rem; }
  .pills { display: flex; flex-wrap: wrap; gap: 10px; }
  .pill {
    padding: 7px 14px;
    border-radius: 8px;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.12);
    font-size: 0.9rem;
    transition: background 0.2s ease, transform 0.2s ease;
  }
  .pill:hover { background: rgba(54,188,247,0.2); transform: scale(1.05); }

  /* Achievements */
  .achv {
    display: flex;
    gap: 16px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 20px;
    margin-bottom: 16px;
    transition: transform 0.25s ease;
  }
  .achv:hover { transform: translateX(6px); }
  .achv .icon { font-size: 1.8rem; }
  .achv h3 { font-size: 1.05rem; }
  .achv .meta { color: var(--muted); font-size: 0.88rem; }

  /* Growing / looking for */
  .list-check { list-style: none; }
  .list-check li { margin-bottom: 10px; color: var(--muted); }
  .list-check li::before { content: "✔ "; color: var(--accent-2); font-weight: bold; }

  /* Contact */
  .contact { text-align: center; }
  .contact .buttons { margin-top: 22px; display: flex; flex-wrap: wrap; gap: 14px; justify-content: center; }
  .btn {
    display: inline-block;
    padding: 12px 26px;
    border-radius: 10px;
    background: linear-gradient(90deg, var(--accent), #2c8fd6);
    color: #fff;
    text-decoration: none;
    font-weight: 600;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }
  .btn:hover { transform: translateY(-3px); box-shadow: 0 10px 24px rgba(54,188,247,0.35); }
  .btn.alt { background: transparent; border: 1px solid var(--accent); }

  footer {
    text-align: center;
    padding: 30px 20px 50px;
    color: var(--muted);
    font-size: 0.9rem;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(18px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
  }
</style>
</head>
<body>

<header class="container">
  <h1>Navaneeth B</h1>
  <p class="role">Full Stack Developer | MERN Stack</p>
  <p class="tagline">Building responsive, scalable web applications that solve real problems</p>
  <div class="badges">
    <a class="badge" href="mailto:navaneeth3239@gmail.com">📧 Email</a>
    <a class="badge" href="https://linkedin.com/in/navaneeth-b-74a4143ab" target="_blank" rel="noopener">💼 LinkedIn</a>
    <a class="badge" href="https://github.com/Navaneeth3239" target="_blank" rel="noopener">💻 GitHub</a>
    <span class="badge open">🟢 Open to Work</span>
  </div>
</header>

<main class="container">

  <section id="about">
    <h2>👋 About Me</h2>
    <p class="lead">I'm a <strong>Full Stack Developer</strong> focused on the <strong>MERN stack</strong>. I build responsive, scalable web applications that solve practical problems, and I care about clean code, clear structure, and a good user experience.</p>
    <p class="lead">I'm also growing my skills in <strong>Artificial Intelligence, Cybersecurity, and Cloud Computing</strong>, and I follow a simple approach on every project: understand the problem, design a practical solution, build it, and improve it.</p>

    <div class="strengths" style="margin-top: 26px;">
      <div class="strength">
        <h4>🧩 Problem-first thinking</h4>
        <p>I start from real user needs, such as donor matching, feedback collection, and fitness tracking.</p>
      </div>
      <div class="strength">
        <h4>⚙️ End-to-end development</h4>
        <p>Comfortable across the stack: responsive UI, REST APIs, and database design.</p>
      </div>
      <div class="strength">
        <h4>📈 Scalability mindset</h4>
        <p>I structure projects so they can handle growing data and users.</p>
      </div>
      <div class="strength">
        <h4>🚀 Fast learner</h4>
        <p>I pick up new tools quickly and apply them to real problems.</p>
      </div>
    </div>
  </section>

  <section id="skills">
    <h2>🛠️ Technical Skills</h2>
    <div class="skill-group">
      <h4>Languages</h4>
      <div class="pills"><span class="pill">Python</span><span class="pill">JavaScript</span></div>
    </div>
    <div class="skill-group">
      <h4>Frontend</h4>
      <div class="pills"><span class="pill">HTML</span><span class="pill">CSS</span><span class="pill">Tailwind CSS</span><span class="pill">React</span></div>
    </div>
    <div class="skill-group">
      <h4>Backend & Database</h4>
      <div class="pills"><span class="pill">Node.js</span><span class="pill">Express.js</span><span class="pill">MongoDB</span><span class="pill">Supabase</span></div>
    </div>
    <div class="skill-group">
      <h4>Tools & Workflow</h4>
      <div class="pills"><span class="pill">Git</span><span class="pill">GitHub</span><span class="pill">VS Code</span><span class="pill">Linux</span><span class="pill">Postman</span><span class="pill">Canva</span></div>
    </div>
  </section>

  <section id="projects">
    <h2>💼 Featured Projects</h2>
    <div class="grid">
      <article class="card">
        <h3>🩸 Life Flow</h3>
        <div class="sub">Blood Bank Management System</div>
        <div class="stack">HTML • Tailwind CSS • JavaScript • Node.js</div>
        <ul>
          <li>Responsive platform connecting blood donors with patients</li>
          <li>Donor registration with OTP authentication and blood search</li>
          <li>Urgent request handling and an admin dashboard</li>
        </ul>
      </article>

      <article class="card">
        <h3>💪 Flourish-Fit</h3>
        <div class="sub">Fitness & Wellness Platform</div>
        <div class="stack">React • Node.js • Express • MongoDB</div>
        <ul>
          <li>MERN platform to track workouts and monitor progress</li>
          <li>Supports users in working toward their health goals</li>
          <li>Modern, responsive, user-friendly interface</li>
        </ul>
      </article>

      <article class="card">
        <h3>📋 College Feedback System</h3>
        <div class="sub">Student Feedback Platform</div>
        <div class="stack">React • Node.js • Express • Supabase</div>
        <ul>
          <li>Collects student feedback</li>
          <li>Generates structured PDF reports</li>
          <li>Built to handle a large number of users</li>
        </ul>
      </article>
    </div>
    <p class="lead" style="margin-top: 22px; text-align: center;">
      📌 More work on my <a href="https://github.com/Navaneeth3239?tab=repositories" target="_blank" rel="noopener" style="color: var(--accent);">GitHub repositories</a>
    </p>
  </section>

  <section id="achievements">
    <h2>🏆 Certifications & Achievements</h2>

    <div class="achv">
      <div class="icon">☁️</div>
      <div>
        <h3>Oracle Certified Foundations Associate</h3>
        <div class="meta">Oracle Cloud Infrastructure 2025 · Issued September 03, 2025 · Valid until September 03, 2027</div>
      </div>
    </div>

    <div class="achv">
      <div class="icon">🥉</div>
      <div>
        <h3>Third Place — Hackathon, Rathinam Grand Fest (RGF)</h3>
        <div class="meta">Rathinam Group of Institutions, Coimbatore · March 2026</div>
      </div>
    </div>

    <div class="achv">
      <div class="icon">📡</div>
      <div>
        <h3>Paper Presentation — POLY FIESTA State-Level Technical Symposium</h3>
        <div class="meta">K.S. Rangasamy Institute of Technology · December 2025</div>
      </div>
    </div>

    <div class="achv">
      <div class="icon">🎖️</div>
      <div>
        <h3>Certificate of Creativity</h3>
        <div class="meta">NP Skills Foundation · June 2026</div>
      </div>
    </div>
  </section>

  <section id="activity">
    <h2>📊 GitHub Activity</h2>
    <p class="lead">Live contribution stats from my GitHub profile.</p>
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=Navaneeth3239&theme=tokyonight&hide_border=true"
         alt="GitHub streak statistics" style="max-width: 100%; border-radius: 12px; margin-top: 10px;" />
  </section>

  <section id="growth">
    <h2>🎯 Areas I'm Growing In</h2>
    <ul class="list-check">
      <li><strong>Cloud:</strong> Building on the Oracle Cloud foundations I've certified in</li>
      <li><strong>AI:</strong> Python and practical AI application development</li>
      <li><strong>Cybersecurity:</strong> Secure authentication and safe API design</li>
      <li><strong>DevOps:</strong> Deployment and CI/CD basics</li>
    </ul>
  </section>

  <section id="looking">
    <h2>🎯 What I'm Looking For</h2>
    <ul class="list-check">
      <li>Full Stack Developer roles where I can own features end-to-end</li>
      <li>Internships and entry-level positions where I can contribute and keep learning</li>
      <li>Teams that value clean code and thoughtful design</li>
    </ul>
  </section>

  <section id="contact" class="contact">
    <h2 style="justify-content: center;">📫 Let's Connect</h2>
    <p class="lead">I'm actively looking for full-time and internship opportunities as a Full Stack Developer.<br>If you're hiring or want to talk tech, I'd be glad to hear from you.</p>
    <div class="buttons">
      <a class="btn" href="mailto:navaneeth3239@gmail.com">📧 Email Me</a>
      <a class="btn alt" href="https://linkedin.com/in/navaneeth-b-74a4143ab" target="_blank" rel="noopener">🔗 LinkedIn</a>
    </div>
  </section>

</main>

<footer>
  <p>© Navaneeth B · Let's build something great together</p>
</footer>

</body>
</html>
