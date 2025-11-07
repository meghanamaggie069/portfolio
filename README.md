<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Polipalli Meghana — Cybersecurity Portfolio</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&family=Roboto+Mono:wght@300;400;700&display=swap" rel="stylesheet">

  <meta name="description" content="Polipalli Meghana — B.E. Cyber Security. Portfolio showcasing skills, projects, and contact.">

  <style>
    :root{
      --bg:#05040a;
      --panel:#0b0b12;
      --neon-pink: #ff2d95;
      --neon-cyan: #00e5ff;
      --neon-purple: #9b5cff;
      --muted:#97a0b3;
      --glass: rgba(255,255,255,0.04);
      --glass-2: rgba(255,255,255,0.02);
      --accent-grad: linear-gradient(90deg,var(--neon-cyan),var(--neon-pink),var(--neon-purple));
    }

    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;}
    body{
      background: radial-gradient(1200px 600px at 10% 10%, rgba(0,229,255,0.05), transparent),
                  radial-gradient(900px 500px at 90% 90%, rgba(255,45,149,0.04), transparent),
                  var(--bg);
      color:#e6eef8;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      overflow-x:hidden;
    }

    /* animated background grid / scanlines */
    .bg-grid{
      position:fixed;inset:0;pointer-events:none;z-index:0;
      background-image:
        linear-gradient(to right, rgba(255,255,255,0.015) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255,255,255,0.01) 1px, transparent 1px);
      background-size: 120px 120px, 120px 120px;
      animation: drift 40s linear infinite;
      mix-blend-mode:screen;
      opacity:0.9;
      filter: blur(12px) hue-rotate(-10deg);
    }
    @keyframes drift{ from{background-position:0 0,0 0} to{background-position:-1200px -600px,1200px 600px} }

    /* container */
    .container{max-width:1100px;margin:0 auto;padding:48px 20px;position:relative;z-index:2;}

    header{
      display:flex;align-items:center;justify-content:space-between;gap:16px;margin-bottom:34px;
    }
    .brand{
      display:flex;gap:14px;align-items:center;
    }
    .logo{
      width:56px;height:56px;border-radius:12px;
      background: linear-gradient(135deg,var(--neon-pink),var(--neon-cyan));
      box-shadow:0 6px 20px rgba(0,0,0,0.6),0 0 24px rgba(0,229,255,0.06), 0 0 40px rgba(255,45,149,0.04) inset;
      display:flex;align-items:center;justify-content:center;font-weight:800;color:#05060a;font-family:Roboto Mono;
    }
    .name-title{
      line-height:1;
    }
    .name-title h1{margin:0;font-size:18px;letter-spacing:0.6px}
    .name-title p{margin:0;color:var(--muted);font-size:12px}

    nav a{color:var(--muted);text-decoration:none;font-weight:600;padding:8px 12px;border-radius:8px}
    nav a:hover{color:var(--neon-cyan);text-shadow:0 0 12px rgba(0,229,255,0.12)}

    /* hero */
    .hero{
      display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:stretch;margin-bottom:40px;
    }

    .card{
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.015));
      border: 1px solid rgba(255,255,255,0.04);
      border-radius:14px;padding:22px;box-shadow:0 6px 30px rgba(6,11,21,0.6);
      backdrop-filter: blur(8px);
    }

    .intro h2{margin:0;font-size:28px}
    .intro p{color:var(--muted);margin-top:10px;line-height:1.45}

    .hero-cta{margin-top:18px;display:flex;gap:12px;align-items:center;}
    .btn{
      display:inline-flex;align-items:center;gap:10px;padding:10px 14px;border-radius:10px;background:transparent;border:1px solid rgba(255,255,255,0.06);color:#eaf6ff;font-weight:600;text-decoration:none;cursor:pointer;
    }
    .btn.primary{
      background: linear-gradient(90deg, rgba(0,229,255,0.08), rgba(255,45,149,0.06));
      box-shadow:0 6px 18px rgba(0,229,255,0.04);
      border: 1px solid rgba(0,229,255,0.18);
    }
    .btn.secondary{color:var(--muted)}

    /* neon code panel */
    .code-panel{
      background:linear-gradient(180deg, rgba(2,6,14,0.9), rgba(6,7,16,0.85));
      border-radius:12px;padding:18px;font-family: "Roboto Mono", monospace;color:#bfefff;position:relative;overflow:hidden;
      min-height:320px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.7);
      border: 1px solid rgba(0,229,255,0.08);
    }

    .code-top{display:flex;gap:10px;align-items:center;margin-bottom:12px}
    .dot{width:12px;height:12px;border-radius:50%;}
    .dot.r{background:linear-gradient(180deg,#ff7ab6,#ff2d95)}
    .dot.y{background:linear-gradient(180deg,#ffd27a,#ffb84a)}
    .dot.g{background:linear-gradient(180deg,#80ffdf,#25d5a6)}

    .code{
      font-family: "Roboto Mono";font-size:13px;white-space:pre-wrap;line-height:1.45;color:#9be8ff;
      text-shadow:0 0 8px rgba(0,229,255,0.04);
      position:relative;
    }

    .code .kw{color: #ff9bd9;}
    .code .str{color: #a8ffdf;}
    .code .num{color: #ffd88f;}
    .code .muted{color: #6b7a8b;}

    /* neon border effect */
    .code-panel::after{
      content:"";position:absolute;inset:0;border-radius:12px;padding:1px;
      background: conic-gradient(from 180deg at 50% 50%, rgba(0,229,255,0.06), rgba(255,45,149,0.06), rgba(155,92,255,0.06));
      -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;pointer-events:none;opacity:0.8;
    }

    /* animated typing caret for code snippet */
    .typing{display:inline-block;border-right:2px solid rgba(255,255,255,0.14);padding-right:6px;animation:blink 1s steps(2) infinite;}
    @keyframes blink{50%{border-color:transparent}}

    /* sections */
    section{margin-bottom:28px}
    h3{margin:0 0 14px 0;font-size:16px;color:#fffbff}
    .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .skill{
      background:var(--glass);padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.02);text-align:center;
    }
    .skill h4{margin:0;font-size:14px}
    .skill p{margin:8px 0 0 0;color:var(--muted);font-size:13px}

    .projects .project{
      display:flex;gap:14px;padding:14px;border-radius:12px;border:1px dashed rgba(255,255,255,0.03);align-items:flex-start;background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);
    }
    .project .meta{flex:1}
    .project .tag{
      padding:6px 8px;border-radius:8px;font-size:12px;background:linear-gradient(90deg,var(--neon-cyan),var(--neon-pink));
      color:#05060a;font-weight:700;display:inline-block;margin-bottom:8px;
    }
    .project p{margin:6px 0 0 0;color:var(--muted);font-size:13px}

    /* contact */
    .contact-card{display:flex;flex-direction:column;gap:10px}
    .contact-row{display:flex;gap:10px;align-items:center}
    .contact-row svg{opacity:0.9}
    .email{color:var(--neon-pink);font-weight:700}

    footer{color:var(--muted);font-size:13px;padding:36px 0;text-align:center}

    /* responsive */
    @media (max-width:980px){
      .hero{grid-template-columns:1fr; }
      .code-panel{min-height:260px}
      .grid-3{grid-template-columns:repeat(2,1fr)}
    }
    @media (max-width:560px){
      .grid-3{grid-template-columns:1fr}
      header{flex-direction:column;align-items:flex-start;gap:10px}
      .logo{width:48px;height:48px}
    }

    /* subtle floating anime-ish particles */
    .particles{position:fixed;left:0;top:0;width:100%;height:100%;pointer-events:none;z-index:1;mix-blend-mode:screen;opacity:0.9}
    .particle{position:absolute;width:6px;height:6px;border-radius:50%;background:var(--neon-cyan);filter:blur(8px);opacity:0.12;animation:float 12s linear infinite}
    @keyframes float{
      0%{transform:translateY(0) scale(0.8)}
      50%{transform:translateY(-180vh) scale(1.5)}
      100%{transform:translateY(-360vh) scale(0.8)}
    }

  </style>
</head>
<body>
  <div class="bg-grid" aria-hidden="true"></div>

  <!-- decorative particles -->
  <div class="particles" aria-hidden="true">
    <!-- generate a few particles with inline style positions -->
    <div class="particle" style="left:8%;top:90%;background:var(--neon-pink);animation-duration:18s;opacity:0.09"></div>
    <div class="particle" style="left:28%;top:80%;background:var(--neon-cyan);animation-duration:14s;opacity:0.08"></div>
    <div class="particle" style="left:52%;top:95%;background:var(--neon-purple);animation-duration:16s;opacity:0.07"></div>
    <div class="particle" style="left:76%;top:92%;background:var(--neon-cyan);animation-duration:13s;opacity:0.06"></div>
    <div class="particle" style="left:42%;top:85%;background:var(--neon-pink);animation-duration:20s;opacity:0.05"></div>
  </div>

  <div class="container">
    <header>
      <div class="brand">
        <div class="logo" aria-hidden="true">PM</div>
        <div class="name-title">
          <h1>Polipalli Meghana</h1>
          <p>B.E. — Cyber Security</p>
        </div>
      </div>

      <nav aria-label="Primary navigation">
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div class="card intro" aria-labelledby="hero-title">
          <h2 id="hero-title">Hi — I'm <span style="background:var(--accent-grad);-webkit-background-clip:text;background-clip:text;color:transparent;">Polipalli Meghana</span></h2>
          <p>Cybersecurity enthusiast and B.E. student specializing in network security, ethical hacking, and digital forensics. I build tools, analyze threats, and love transforming complex defensive problems into elegant solutions.</p>

          <div class="hero-cta">
            <a class="btn primary" href="#projects">View Projects</a>
            <a class="btn secondary" href="#contact">Contact Me</a>
          </div>

          <!-- quick cards -->
          <div style="display:flex;gap:10px;margin-top:18px;">
            <div style="padding:10px;border-radius:10px;background:var(--glass);border:1px solid rgba(255,255,255,0.02)">
              <div style="font-weight:800;font-size:18px">B.E.</div>
              <div style="font-size:12px;color:var(--muted)">Cyber Security</div>
            </div>
            <div style="padding:10px;border-radius:10px;background:var(--glass);border:1px solid rgba(255,255,255,0.02)">
              <div style="font-weight:800;font-size:18px">Email</div>
              <div style="font-size:12px;color:var(--muted)">polipallimeghana@gmail.com</div>
            </div>
          </div>
        </div>

        <!-- code / visual panel -->
        <aside class="code-panel" aria-label="Animated code example">
          <div class="code-top">
            <span class="dot r" aria-hidden="true"></span>
            <span class="dot y" aria-hidden="true"></span>
            <span class="dot g" aria-hidden="true"></span>
            <div style="flex:1"></div>
            <div style="font-size:12px;color:var(--muted)">Live Simulation</div>
          </div>

          <pre class="code" id="code-sample" aria-hidden="true">
<span class="muted">// anime-style cyberpunk shell</span>
<span class="kw">init</span>() {
  <span class="kw">const</span> user = "<span class="str">Polipalli Meghana</span>";
  <span class="kw">const</span> role = "<span class="str">B.E. Cyber Security</span>";

  <span class="muted">// check modules</span>
  <span class="kw">if</span>(scan("network") &amp;&amp; exploit.test()) {
    <span class="kw">console</span>.log("<span class="str">threat detected — countermeasures deployed</span>");
  } <span class="kw">else</span> {
    <span class="kw">console</span>.log("<span class="str">learning mode — analysing packets</span>");
  }
}
          </pre>

          <!-- dynamic typed line -->
          <div style="position:absolute;left:20px;right:20px;bottom:18px;font-family:Roboto Mono;font-size:13px;color:var(--neon-cyan);">
            <span id="typed" class="typing"></span>
          </div>
        </aside>
      </section>

      <!-- About -->
      <section id="about" class="card" aria-labelledby="about-title">
        <h3 id="about-title">About</h3>
        <p>I am a cybersecurity student focused on practical defensive security and ethical hacking. My interests include penetration testing, incident response, malware analysis, and secure network architecture. I enjoy building small tools that automate repetitive triage tasks and participating in CTFs to sharpen my skills.</p>
        <p style="color:var(--muted);margin-top:8px;font-size:14px">This site is a compact showcase — scroll down to see skills, projects, and a quick contact form.</p>
      </section>

      <!-- Skills -->
      <section id="skills">
        <h3>Skills</h3>
        <div class="grid-3">
          <div class="skill card">
            <h4>Technical</h4>
            <p>Python, Bash, C, Networking, Wireshark, Nmap, Metasploit</p>
          </div>
          <div class="skill card">
            <h4>Security</h4>
            <p>Penetration Testing, Vulnerability Assessment, Digital Forensics, Threat Hunting</p>
          </div>
          <div class="skill card">
            <h4>Tools & OS</h4>
            <p>Linux, Kali, Burp Suite, Ghidra (basic), Docker</p>
          </div>
        </div>
      </section>

      <!-- Projects -->
      <section id="projects">
        <h3>Projects</h3>
        <div class="projects">
          <!-- sample project 1 -->
          <div class="project card">
            <div style="width:90px;height:60px;border-radius:8px;background:linear-gradient(135deg,var(--neon-purple),var(--neon-cyan));flex-shrink:0;display:flex;align-items:center;justify-content:center;font-weight:800;color:#05060a">P1</div>
            <div class="meta">
              <div class="tag">Phishing Detector</div>
              <p>Developed a heuristic-based phishing page detector using URL & DOM attribute analysis. Built as a prototype Python tool that flags suspicious forms and scripts.</p>
            </div>
          </div>

          <!-- sample project 2 -->
          <div class="project card">
            <div style="width:90px;height:60px;border-radius:8px;background:linear-gradient(135deg,var(--neon-cyan),var(--neon-pink));flex-shrink:0;display:flex;align-items:center;justify-content:center;font-weight:800;color:#05060a">P2</div>
            <div class="meta">
              <div class="tag">Network Scanner</div>
              <p>Scaled-up Nmap wrapper with structured JSON output, used for quick host inventory and vulnerability surface mapping in lab networks.</p>
            </div>
          </div>

          <!-- sample project 3 -->
          <div class="project card">
            <div style="width:90px;height:60px;border-radius:8px;background:linear-gradient(135deg,var(--neon-pink),var(--neon-purple));flex-shrink:0;display:flex;align-items:center;justify-content:center;font-weight:800;color:#05060a">P3</div>
            <div class="meta">
              <div class="tag">CTF Writeups</div>
              <p>Collection of walk-throughs for beginner/intermediate CTF challenges focusing on web exploitation and crypto tasks.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact">
        <h3>Contact</h3>
        <div class="card contact-card">
          <div class="contact-row">
            <!-- email icon -->
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M3 6.5h18v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1v-11z" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" opacity="0.9"/><path d="M21 6.5L12 13 3 6.5" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" opacity="0.9"/></svg>
            <div>Email</div>
            <div style="flex:1"></div>
            <a class="email" href="mailto:polipallimeghana@gmail.com">polipallimeghana@gmail.com</a>
          </div>

          <div class="contact-row" style="justify-content:space-between;">
            <div>
              <div style="font-size:13px;color:var(--muted)">GitHub</div>
              <div style="font-weight:700">github.com/your-username</div>
            </div>
            <div>
              <div style="font-size:13px;color:var(--muted)">LinkedIn</div>
              <div style="font-weight:700">linkedin.com/in/your-profile</div>
            </div>
          </div>

          <!-- small contact form (client-side) -->
          <form id="contact-form" style="display:flex;flex-direction:column;gap:8px;margin-top:6px;">
            <input id="name" name="name" placeholder="Your name" style="padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit" />
            <input id="email" name="email" placeholder="Your email" style="padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit" />
            <textarea id="message" name="message" rows="3" placeholder="Message" style="padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit"></textarea>
            <div style="display:flex;gap:8px;">
              <button type="button" class="btn primary" id="sendBtn">Send (opens email)</button>
              <button type="button" class="btn" id="downloadBtn">Download vCard</button>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer>
      © <span id="year"></span> Polipalli Meghana · Built with a cyberpunk anime aesthetic — crafted for recruiters & collaborators.
    </footer>
  </div>

  <script>
    // populate year
    document.getElementById('year').textContent = new Date().getFullYear();

    // typed lines for code-panel (anime "status" lines)
    const typedEl = document.getElementById('typed');
    const lines = [
      "sudo ./defense --scan --deploy",
      "ctf> analyze payload.bin",
      "intrusion: 0x1A4F — quarantined",
      "learning: updating signature-db",
      "connect: vpn://secure-node — ok"
    ];
    let idx = 0;
    let charIdx = 0;
    let forward = true;

    function typeTick(){
      const current = lines[idx];
      if(forward){
        charIdx++;
        if(charIdx > current.length){
          forward = false;
          setTimeout(typeTick, 900);
          return;
        }
      } else {
        charIdx--;
        if(charIdx < 0){
          forward = true;
          idx = (idx+1) % lines.length;
        }
      }
      typedEl.textContent = current.slice(0,charIdx);
      setTimeout(typeTick, forward ? 40 : 20);
    }
    typeTick();

    // simple smooth scroll for nav
    document.querySelectorAll('nav a, .hero-cta a').forEach(a=>{
      a.addEventListener('click', (e)=>{
        if(a.hash){
          e.preventDefault();
          const target = document.querySelector(a.hash);
          if(target) target.scrollIntoView({behavior:'smooth',block:'start'});
        }
      });
    });

    // contact form "send" opens mail client
    document.getElementById('sendBtn').addEventListener('click', ()=>{
      const name = document.getElementById('name').value || 'Sender';
      const email = document.getElementById('email').value || '';
      const message = document.getElementById('message').value || '';
      const subject = encodeURIComponent('Portfolio Contact — ' + name);
      const body = encodeURIComponent(
        'Name: ' + name + '\\nEmail: ' + email + '\\n\\n' + message
      );
      window.location.href = `mailto:polipallimeghana@gmail.com?subject=${subject}&body=${body}`;
    });

    // download vCard
    document.getElementById('downloadBtn').addEventListener('click', ()=>{
      const vcard = [
        'BEGIN:VCARD',
        'VERSION:3.0',
        'FN:Polipalli Meghana',
        'TITLE:B.E. Cyber Security',
        'EMAIL;TYPE=INTERNET:polipallimeghana@gmail.com',
        'END:VCARD'
      ].join('\\n');
      const blob = new Blob([vcard], {type:'text/vcard'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'Polipalli_Meghana.vcf'; document.body.appendChild(a); a.click();
      a.remove(); URL.revokeObjectURL(url);
    });

    // small responsive tweak: change hero order on very small screens
    (function(){
      const mq = window.matchMedia('(max-width:560px)');
      function adapt(e){
        const hero = document.querySelector('.hero');
        if(e.matches) hero.style.gridTemplateColumns = '1fr';
        else hero.style.gridTemplateColumns = '1fr 420px';
      }
      adapt(mq); mq.addEventListener('change', adapt);
    })();

  </script>
</body>
</html>
