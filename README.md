<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Faizan Mir — Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600;700&family=IBM+Plex+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<style>
/* ============================================================
   ⚙️  EDIT ME: COLORS
   Change these variables to re-theme the whole site.
   ============================================================ */
:root{
  --bg:            #0A0E17;
  --bg-panel:      #10182B;
  --bg-panel-2:    #141F38;
  --line:          #232F4B;
  --text:          #E7EAF2;
  --text-dim:      #8B93AD;
  --amber:         #F2A93B;  /* SLA / attention */
  --teal:          #2DD9C4;  /* resolved / CSAT  */
  --coral:         #FF6B5F;  /* escalation        */
  --violet:        #8B7CF6;  /* partner / B2B      */
}

*{ margin:0; padding:0; box-sizing:border-box; }

html{ scroll-behavior:smooth; }

body{
  background:var(--bg);
  color:var(--text);
  font-family:'IBM Plex Sans', sans-serif;
  font-weight:400;
  overflow-x:hidden;
}

::selection{ background:var(--amber); color:#0A0E17; }

a{ color:inherit; }

/* Focus visibility */
a:focus-visible, button:focus-visible{
  outline:2px solid var(--teal);
  outline-offset:3px;
}

.mono{ font-family:'IBM Plex Mono', monospace; }

.eyebrow{
  font-family:'IBM Plex Mono', monospace;
  font-size:0.72rem;
  letter-spacing:0.18em;
  text-transform:uppercase;
  color:var(--text-dim);
  display:flex;
  align-items:center;
  gap:0.6rem;
}
.eyebrow::before{
  content:'';
  width:6px; height:6px;
  border-radius:50%;
  background:var(--teal);
  box-shadow:0 0 8px var(--teal);
  flex-shrink:0;
}

.wrap{
  max-width:1080px;
  margin:0 auto;
  padding:0 1.75rem;
}

/* ---------------- NAV ---------------- */
nav{
  position:fixed;
  top:0; left:0; right:0;
  z-index:50;
  backdrop-filter:blur(10px);
  background:rgba(10,14,23,0.72);
  border-bottom:1px solid var(--line);
}
nav .wrap{
  display:flex;
  align-items:center;
  justify-content:space-between;
  height:60px;
  max-width:1080px;
}
.nav-id{
  font-family:'IBM Plex Mono', monospace;
  font-size:0.85rem;
  letter-spacing:0.05em;
  color:var(--text);
}
.nav-id span{ color:var(--teal); }
.nav-links{
  display:flex;
  gap:2rem;
  list-style:none;
  font-family:'IBM Plex Mono', monospace;
  font-size:0.75rem;
  letter-spacing:0.08em;
  text-transform:uppercase;
}
.nav-links a{
  text-decoration:none;
  color:var(--text-dim);
  transition:color .2s ease;
  position:relative;
}
.nav-links a:hover{ color:var(--text); }
@media(max-width:640px){ .nav-links{ display:none; } }

/* ---------------- HERO ---------------- */
.hero{
  position:relative;
  min-height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  padding-top:60px;
  overflow:hidden;
}
#hero-canvas{
  position:absolute;
  inset:0;
  z-index:0;
  cursor:grab;
}
#hero-canvas:active{ cursor:grabbing; }

.hero-content{
  position:relative;
  z-index:2;
  pointer-events:none;
}
.hero-content .wrap{ pointer-events:none; }
.hero-content a, .hero-content button{ pointer-events:auto; }

.hero-fade{
  position:absolute;
  inset:0;
  z-index:1;
  background:radial-gradient(ellipse at 30% 45%, rgba(10,14,23,0.15) 0%, rgba(10,14,23,0.55) 45%, rgba(10,14,23,0.96) 78%);
}

.hero-name{
  font-family:'IBM Plex Mono', monospace;
  font-weight:700;
  font-size:clamp(2.6rem, 8vw, 5.6rem);
  line-height:0.98;
  letter-spacing:-0.02em;
  margin:1.1rem 0 0.9rem;
}
.hero-name .accent{ color:var(--teal); }

.hero-role{
  font-size:clamp(1rem, 2.2vw, 1.3rem);
  color:var(--text-dim);
  max-width:640px;
  line-height:1.55;
  margin-bottom:2.2rem;
  font-weight:300;
}
.hero-role strong{ color:var(--text); font-weight:500; }

.hero-cta{
  display:flex;
  flex-wrap:wrap;
  gap:0.9rem;
  margin-bottom:3rem;
}
.btn{
  font-family:'IBM Plex Mono', monospace;
  font-size:0.78rem;
  letter-spacing:0.06em;
  text-transform:uppercase;
  padding:0.85rem 1.4rem;
  border-radius:3px;
  text-decoration:none;
  transition:transform .15s ease, box-shadow .15s ease;
  display:inline-flex;
  align-items:center;
  gap:0.5rem;
}
.btn-primary{
  background:var(--teal);
  color:#06110F;
  font-weight:600;
}
.btn-primary:hover{ transform:translateY(-2px); box-shadow:0 8px 24px rgba(45,217,196,0.25); }
.btn-ghost{
  border:1px solid var(--line);
  color:var(--text);
  background:rgba(255,255,255,0.02);
}
.btn-ghost:hover{ border-color:var(--teal); color:var(--teal); transform:translateY(-2px); }

.scroll-cue{
  position:absolute;
  bottom:2.2rem;
  left:50%;
  transform:translateX(-50%);
  z-index:2;
  font-family:'IBM Plex Mono', monospace;
  font-size:0.68rem;
  letter-spacing:0.15em;
  color:var(--text-dim);
  text-transform:uppercase;
  display:flex;
  flex-direction:column;
  align-items:center;
  gap:0.5rem;
  animation:bob 2.4s ease-in-out infinite;
}
.scroll-cue .stem{ width:1px; height:26px; background:linear-gradient(var(--teal), transparent); }
@keyframes bob{ 0%,100%{ transform:translate(-50%,0);} 50%{ transform:translate(-50%,6px);} }

/* ---------------- SECTION SHELL ---------------- */
section{ position:relative; padding:6.5rem 0; }
.section-head{ margin-bottom:2.8rem; }
.section-title{
  font-family:'IBM Plex Mono', monospace;
  font-weight:600;
  font-size:clamp(1.5rem, 3.4vw, 2.1rem);
  margin-top:0.6rem;
  letter-spacing:-0.01em;
}
.section-sub{
  color:var(--text-dim);
  max-width:620px;
  margin-top:0.7rem;
  line-height:1.6;
  font-weight:300;
}
.divider{
  height:1px;
  background:linear-gradient(90deg, var(--line), transparent);
  margin:0 0 0;
}

/* ---------------- PROFILE ---------------- */
.profile-text{
  font-size:1.05rem;
  line-height:1.85;
  color:#C7CCDD;
  max-width:720px;
  font-weight:300;
}
.profile-text strong{ color:var(--text); font-weight:500; }

/* ---------------- METRICS ---------------- */
.metrics{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:1px;
  background:var(--line);
  border:1px solid var(--line);
  border-radius:6px;
  overflow:hidden;
  margin-top:2rem;
}
.metric{
  background:var(--bg-panel);
  padding:1.9rem 1.6rem;
  transition:background .2s ease;
}
.metric:hover{ background:var(--bg-panel-2); }
.metric .val{
  font-family:'IBM Plex Mono', monospace;
  font-weight:700;
  font-size:2.1rem;
  color:var(--teal);
  line-height:1;
}
.metric .label{
  margin-top:0.6rem;
  font-size:0.82rem;
  color:var(--text-dim);
  line-height:1.4;
}
@media(max-width:700px){ .metrics{ grid-template-columns:1fr; } }

/* ---------------- EXPERIENCE (ops log) ---------------- */
.log{
  border:1px solid var(--line);
  border-radius:6px;
  overflow:hidden;
  margin-top:2rem;
}
.log-entry{
  padding:2rem 1.9rem;
  background:var(--bg-panel);
  border-bottom:1px solid var(--line);
  perspective:900px;
}
.log-entry:last-child{ border-bottom:none; }
.log-card{
  transition:transform .25s ease;
  transform-style:preserve-3d;
}
.log-entry:hover .log-card{
  transform:rotateX(1.5deg) rotateY(-1.5deg) translateZ(4px);
}
.log-top{
  display:flex;
  flex-wrap:wrap;
  align-items:baseline;
  justify-content:space-between;
  gap:0.6rem;
  margin-bottom:0.3rem;
}
.log-role{
  font-family:'IBM Plex Mono', monospace;
  font-weight:600;
  font-size:1.15rem;
}
.log-tag{
  font-family:'IBM Plex Mono', monospace;
  font-size:0.68rem;
  letter-spacing:0.1em;
  text-transform:uppercase;
  padding:0.25rem 0.55rem;
  border-radius:3px;
  border:1px solid currentColor;
  white-space:nowrap;
}
.log-meta{
  display:flex;
  gap:0.9rem;
  flex-wrap:wrap;
  font-size:0.85rem;
  color:var(--text-dim);
  margin-bottom:1.1rem;
}
.log-meta .co{ color:var(--text); font-weight:500; }
.log-bullets{
  list-style:none;
  display:flex;
  flex-direction:column;
  gap:0.65rem;
}
.log-bullets li{
  position:relative;
  padding-left:1.15rem;
  font-size:0.95rem;
  line-height:1.6;
  color:#C7CCDD;
  font-weight:300;
}
.log-bullets li::before{
  content:'▸';
  position:absolute;
  left:0;
  color:var(--teal);
  font-size:0.8rem;
  top:0.2rem;
}

/* ---------------- SKILLS ---------------- */
.skill-groups{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(260px,1fr));
  gap:1.4rem;
  margin-top:2rem;
}
.skill-group{
  border:1px solid var(--line);
  border-radius:6px;
  padding:1.5rem 1.5rem 1.6rem;
  background:var(--bg-panel);
}
.skill-group h4{
  font-family:'IBM Plex Mono', monospace;
  font-size:0.72rem;
  letter-spacing:0.1em;
  text-transform:uppercase;
  color:var(--text-dim);
  margin-bottom:1rem;
}
.pill-row{ display:flex; flex-wrap:wrap; gap:0.5rem; }
.pill{
  font-size:0.82rem;
  padding:0.4rem 0.75rem;
  border-radius:3px;
  background:var(--bg-panel-2);
  border:1px solid var(--line);
  color:var(--text);
}

/* ---------------- EDU + ACCOMPLISH ---------------- */
.two-col{
  display:grid;
  grid-template-columns:1.3fr 1fr;
  gap:1.4rem;
  margin-top:2rem;
}
@media(max-width:800px){ .two-col{ grid-template-columns:1fr; } }
.panel{
  border:1px solid var(--line);
  border-radius:6px;
  padding:1.7rem;
  background:var(--bg-panel);
}
.panel h4{
  font-family:'IBM Plex Mono', monospace;
  font-size:0.72rem;
  letter-spacing:0.1em;
  text-transform:uppercase;
  color:var(--text-dim);
  margin-bottom:1.1rem;
}
.edu-item{ margin-bottom:1.1rem; }
.edu-item:last-child{ margin-bottom:0; }
.edu-item .school{ font-weight:500; font-size:0.98rem; }
.edu-item .deg{ color:var(--text-dim); font-size:0.85rem; margin-top:0.2rem; }
.edu-item .yr{ font-family:'IBM Plex Mono', monospace; font-size:0.72rem; color:var(--violet); margin-top:0.25rem; }

.accomplish-item{
  display:flex;
  align-items:flex-start;
  gap:0.7rem;
  font-size:0.92rem;
  color:#C7CCDD;
  font-weight:300;
  line-height:1.5;
}
.accomplish-item::before{ content:'★'; color:var(--amber); flex-shrink:0; }

/* ---------------- FOOTER / CONTACT ---------------- */
footer{
  padding:5.5rem 0 3rem;
  border-top:1px solid var(--line);
  margin-top:2rem;
}
.footer-title{
  font-family:'IBM Plex Mono', monospace;
  font-weight:700;
  font-size:clamp(1.8rem,4.5vw,2.6rem);
  margin-bottom:1rem;
}
.footer-title .accent{ color:var(--teal); }
.contact-grid{
  display:flex;
  flex-wrap:wrap;
  gap:1rem;
  margin-top:2rem;
}
.contact-chip{
  display:flex;
  align-items:center;
  gap:0.6rem;
  padding:0.85rem 1.2rem;
  border:1px solid var(--line);
  border-radius:4px;
  text-decoration:none;
  font-family:'IBM Plex Mono', monospace;
  font-size:0.82rem;
  color:var(--text);
  transition:border-color .2s ease, color .2s ease;
}
.contact-chip:hover{ border-color:var(--teal); color:var(--teal); }
.footer-bottom{
  margin-top:3.5rem;
  padding-top:1.6rem;
  border-top:1px solid var(--line);
  font-size:0.75rem;
  color:var(--text-dim);
  font-family:'IBM Plex Mono', monospace;
  display:flex;
  justify-content:space-between;
  flex-wrap:wrap;
  gap:0.6rem;
}

@media (prefers-reduced-motion: reduce){
  html{ scroll-behavior:auto; }
  .scroll-cue{ animation:none; }
  .log-card{ transition:none; }
}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="nav-id">FM<span>_</span>OPS.LOG</div>
    <ul class="nav-links">
      <li><a href="#profile">Profile</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#education">Education</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </div>
</nav>

<!-- ================= HERO ================= -->
<section class="hero">
  <canvas id="hero-canvas" aria-hidden="true"></canvas>
  <div class="hero-fade"></div>
  <div class="hero-content">
    <div class="wrap">
      <div class="eyebrow">Live network · drag to rotate</div>
      <h1 class="hero-name">FAIZAN <span class="accent">MIR</span></h1>
      <p class="hero-role">
        <strong>Stakeholder &amp; partner operations</strong> across Zomato, Amazon, and TELUS Digital —
        the person restaurant partners, delivery partners, and customers get routed to
        when something breaks.
      </p>
      <div class="hero-cta">
        <a class="btn btn-primary" href="#experience">View experience</a>
        <a class="btn btn-ghost" href="mailto:faizanmir.work@gmail.com">Get in touch</a>
      </div>
    </div>
  </div>
  <div class="scroll-cue"><span class="stem"></span>scroll</div>
</section>

<!-- ================= PROFILE ================= -->
<section id="profile">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow">01 — Profile</div>
      <h2 class="section-title">Built for the hard middle of a conversation.</h2>
    </div>
    <p class="profile-text" id="profile-text">
      Relationship-driven professional with hands-on experience managing restaurant partners,
      delivery partners, and customers at <strong>Eternal (Zomato)</strong>, <strong>Amazon</strong>,
      and <strong>TELUS Digital</strong> in target-driven environments. Skilled at resolving partner
      conflicts, coordinating across operations, logistics, and support teams while hitting
      <strong>SLA, CSAT, and quality</strong> targets. With effective communication, has de-escalated
      customer issues and managed stakeholder relationships with ease.
    </p>

    <div class="metrics" id="metrics-grid">
      <!-- populated by JS from CONFIG.metrics -->
    </div>
  </div>
</section>

<!-- ================= EXPERIENCE ================= -->
<section id="experience">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow">02 — Work Experience</div>
      <h2 class="section-title">Case log</h2>
      <p class="section-sub">Three roles, one thread: owning the relationship when B2B and B2C collide.</p>
    </div>
    <div class="log" id="experience-log"></div>
  </div>
</section>

<!-- ================= SKILLS ================= -->
<section id="skills">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow">03 — Skills &amp; Tools</div>
      <h2 class="section-title">Systems on hand</h2>
    </div>
    <div class="skill-groups" id="skills-grid"></div>
  </div>
</section>

<!-- ================= EDUCATION + ACCOMPLISHMENTS ================= -->
<section id="education">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow">04 — Education &amp; Accomplishments</div>
      <h2 class="section-title">Record</h2>
    </div>
    <div class="two-col">
      <div class="panel">
        <h4>Education</h4>
        <div id="edu-list"></div>
      </div>
      <div class="panel">
        <h4>Accomplishments</h4>
        <div id="accomplish-list" style="display:flex; flex-direction:column; gap:0.8rem;"></div>
      </div>
    </div>
  </div>
</section>

<!-- ================= CONTACT / FOOTER ================= -->
<footer id="contact">
  <div class="wrap">
    <div class="eyebrow">05 — Contact</div>
    <h2 class="footer-title">Let's route this <span class="accent">to a resolution.</span></h2>
    <p class="section-sub">Open to relationship management, partner ops, and customer experience roles.</p>
    <div class="contact-grid" id="contact-grid"></div>
    <div class="footer-bottom">
      <span>© <span id="year"></span> Faizan Mir</span>
      <span>Built as an editable single-file portfolio</span>
    </div>
  </div>
</footer>

<script>
/* ================================================================
   ⚙️  EDIT ME: ALL CONTENT LIVES HERE
   Change any text/values below — the page rebuilds itself from
   this object. No need to touch HTML or the 3D code beneath it.
   ================================================================ */
const CONFIG = {
  name: "Faizan Mir",
  email: "faizanmir.work@gmail.com",
  phone: "8493060047",
  linkedin: "https://www.linkedin.com/in/faixanmir/",
  github: "https://github.com/faixanmir",
  location: "Gurugram",

  metrics: [
    { val: "Top 1.5%", label: "Rank 24 of 1,800+ agents on Zomato's Nugget performance tool" },
    { val: "100+", label: "Restaurant partners tracked for FSSAI license renewal & compliance" },
    { val: "300+", label: "Delivery partners onboarded at TELUS Digital" },
  ],

  experience: [
    {
      role: "Customer Delight Associate",
      company: "Eternal (Zomato)",
      dates: "Jan 2026 — Jul 2026",
      tag: "B2B + B2C",
      tagColor: "var(--teal)",
      bullets: [
        "Acted as the primary point of contact for restaurant partners, delivery partners, and customers — resolving day-to-day operational issues via chat, email, and voice.",
        "Managed partner-facing order issues: delays, cancellations, refunds, and payment disputes, while protecting partner relationships and keeping customers satisfied.",
        "Owned and escalated complex, high-stakes cases end-to-end, coordinating with internal teams to drive timely resolution.",
        "Partnered cross-functionally with operations and support teams to identify recurring issues and improve overall partner experience.",
        "Acted as a bridge between B2B and B2C, enabling conflict resolution and satisfaction across key stakeholders.",
        "Top 1.5% performer (Rank 24 of 1,800+) on Zomato's Nugget performance tool; consistently maintained maximum CSAT scores.",
        "Tracked FSSAI license expiry for 100+ restaurant partners, coordinating with KAMs and partners to ensure timely renewals and compliance.",
      ]
    },
    {
      role: "Customer Service Associate (Contract)",
      company: "Amazon Pvt. Ltd. — Remote",
      dates: "May 2025 — Nov 2025",
      tag: "SLA / CSAT",
      tagColor: "var(--amber)",
      bullets: [
        "Managed end-to-end query resolution for customers across phone, chat, and email, building trust through clear and timely communication.",
        "Handled order, return, refund, and account issues while maintaining SLA compliance and hitting CSAT targets month over month.",
        "Escalated and tracked complex cases, coordinating with internal stakeholders to close the loop quickly.",
      ]
    },
    {
      role: "Customer Service Ambassador",
      company: "TELUS Digital",
      dates: "Nov 2024 — May 2025",
      tag: "Onboarding",
      tagColor: "var(--violet)",
      bullets: [
        "Delivered fast, human-first support across chat, email, and voice channels for a high-volume account, breaking down complex issues into simple, actionable solutions.",
        "Worked cross-functionally with internal teams to unblock recurring customer problems and keep case handling smooth and accurate.",
        "Onboarded 300+ delivery partners.",
      ]
    },
    {
      role: "Fundraising Volunteer",
      company: "Social Impact Initiative — Internship",
      dates: "Dec 2022 — Feb 2023",
      tag: "Early Stint",
      tagColor: "var(--coral)",
      bullets: [
        "Planned fundraising campaigns and built relationships with donors and volunteers, driving higher participation — an early stint in stakeholder and relationship management.",
      ]
    },
  ],

  skills: [
    {
      group: "Stakeholder & Relationship",
      items: ["Stakeholder Communication", "Key Account & Partner Management", "Onboarding & Relationship Building", "Escalation Resolution"]
    },
    {
      group: "Coordination & Delivery",
      items: ["Project Coordination & Execution", "Cross-Functional Coordination", "CRM & Case Management", "SLA / CSAT / Target Delivery", "Data-Driven Problem Solving"]
    },
    {
      group: "Tools",
      items: ["MS PowerPoint & Reporting", "DaVinci Resolve", "Adobe Premiere Pro"]
    },
  ],

  education: [
    { school: "University of Delhi", deg: "B.A. (Hons.) History", yr: "2021 — 2024" },
    { school: "Jawahar Navodaya Vidyalaya, Srinagar (J&K)", deg: "Class XII (CBSE), Humanities", yr: "2020 — 2021" },
  ],

  accomplishments: [
    "Represented at Football Nationals × 3",
  ],

  /* Nodes for the 3D hub visualization on the hero.
     "type" controls color: hub | b2b | b2c | org */
  networkNodes: [
    { label: "Restaurant\nPartners", type: "b2b" },
    { label: "Delivery\nPartners", type: "b2b" },
    { label: "Customers", type: "b2c" },
    { label: "Zomato", type: "org" },
    { label: "Amazon", type: "org" },
    { label: "TELUS\nDigital", type: "org" },
    { label: "Ops &\nSupport", type: "b2b" },
    { label: "KAM\nTeams", type: "b2b" },
  ],
};

/* ================================================================
   RENDER CONTENT FROM CONFIG (no need to edit below this line)
   ================================================================ */
document.getElementById('year').textContent = new Date().getFullYear();

// Metrics
const metricsGrid = document.getElementById('metrics-grid');
CONFIG.metrics.forEach(m => {
  const el = document.createElement('div');
  el.className = 'metric';
  el.innerHTML = `<div class="val mono">${m.val}</div><div class="label">${m.label}</div>`;
  metricsGrid.appendChild(el);
});

// Experience log
const log = document.getElementById('experience-log');
CONFIG.experience.forEach(job => {
  const entry = document.createElement('div');
  entry.className = 'log-entry';
  entry.innerHTML = `
    <div class="log-card">
      <div class="log-top">
        <div class="log-role">${job.role}</div>
        <div class="log-tag mono" style="color:${job.tagColor}">${job.tag}</div>
      </div>
      <div class="log-meta">
        <span class="co">${job.company}</span>
        <span class="mono">${job.dates}</span>
      </div>
      <ul class="log-bullets">
        ${job.bullets.map(b => `<li>${b}</li>`).join('')}
      </ul>
    </div>
  `;
  log.appendChild(entry);
});

// Skills
const skillsGrid = document.getElementById('skills-grid');
CONFIG.skills.forEach(group => {
  const el = document.createElement('div');
  el.className = 'skill-group';
  el.innerHTML = `<h4>${group.group}</h4><div class="pill-row">${group.items.map(i => `<span class="pill">${i}</span>`).join('')}</div>`;
  skillsGrid.appendChild(el);
});

// Education
const eduList = document.getElementById('edu-list');
CONFIG.education.forEach(e => {
  const el = document.createElement('div');
  el.className = 'edu-item';
  el.innerHTML = `<div class="school">${e.school}</div><div class="deg">${e.deg}</div><div class="yr">${e.yr}</div>`;
  eduList.appendChild(el);
});

// Accomplishments
const accList = document.getElementById('accomplish-list');
CONFIG.accomplishments.forEach(a => {
  const el = document.createElement('div');
  el.className = 'accomplish-item';
  el.innerHTML = `<span>${a}</span>`;
  accList.appendChild(el);
});

// Contact chips
const contactGrid = document.getElementById('contact-grid');
const contacts = [
  { label: CONFIG.email, href: `mailto:${CONFIG.email}` },
  { label: CONFIG.phone, href: `tel:${CONFIG.phone}` },
  { label: "LinkedIn", href: CONFIG.linkedin },
  { label: "GitHub", href: CONFIG.github },
  { label: CONFIG.location, href: null },
];
contacts.forEach(c => {
  const el = document.createElement(c.href ? 'a' : 'div');
  el.className = 'contact-chip';
  if (c.href) { el.href = c.href; el.target = c.href.startsWith('http') ? '_blank' : '_self'; el.rel = 'noopener'; }
  el.textContent = c.label;
  contactGrid.appendChild(el);
});

/* ================================================================
   3D STAKEHOLDER NETWORK — hero background
   Faizan (hub) at center, connected to the partners/orgs he
   coordinates between. Drag to rotate, auto-spins when idle.
   ================================================================ */
(function(){
  const canvas = document.getElementById('hero-canvas');
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
  camera.position.set(0, 0.4, 9.5);

  const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer.setSize(window.innerWidth, window.innerHeight);

  const group = new THREE.Group();
  scene.add(group);

  const colorFor = (type) => {
    if (type === 'b2b') return 0x8b7cf6;   // violet
    if (type === 'b2c') return 0xff6b5f;   // coral
    if (type === 'org') return 0xf2a93b;   // amber
    return 0x2dd9c4; // teal (hub)
  };

  // Hub (Faizan)
  const hubGeo = new THREE.IcosahedronGeometry(0.62, 1);
  const hubMat = new THREE.MeshBasicMaterial({ color: 0x2dd9c4, wireframe: true, transparent: true, opacity: 0.9 });
  const hub = new THREE.Mesh(hubGeo, hubMat);
  group.add(hub);

  const hubCore = new THREE.Mesh(
    new THREE.IcosahedronGeometry(0.3, 0),
    new THREE.MeshBasicMaterial({ color: 0x2dd9c4 })
  );
  group.add(hubCore);

  // Orbit nodes
  const nodeCount = CONFIG.networkNodes.length;
  const radius = 3.4;
  const nodeGroup = new THREE.Group();
  group.add(nodeGroup);

  const linesMat = [];
  CONFIG.networkNodes.forEach((n, i) => {
    const phi = Math.acos(1 - 2 * (i + 0.5) / nodeCount);
    const theta = Math.PI * (1 + Math.sqrt(5)) * (i + 0.5);
    const x = radius * Math.cos(theta) * Math.sin(phi);
    const y = radius * Math.sin(theta) * Math.sin(phi) * 0.72;
    const z = radius * Math.cos(phi);

    const color = colorFor(n.type);
    const nodeMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.14, 16, 16),
      new THREE.MeshBasicMaterial({ color })
    );
    nodeMesh.position.set(x, y, z);
    nodeGroup.add(nodeMesh);

    const glow = new THREE.Mesh(
      new THREE.SphereGeometry(0.24, 12, 12),
      new THREE.MeshBasicMaterial({ color, transparent: true, opacity: 0.15 })
    );
    glow.position.copy(nodeMesh.position);
    nodeGroup.add(glow);

    const lineGeo = new THREE.BufferGeometry().setFromPoints([
      new THREE.Vector3(0, 0, 0),
      nodeMesh.position.clone()
    ]);
    const lineMat = new THREE.LineBasicMaterial({ color, transparent: true, opacity: 0.35 });
    const line = new THREE.Line(lineGeo, lineMat);
    nodeGroup.add(line);
    linesMat.push(lineMat);
  });

  // Ambient particles for depth
  const starGeo = new THREE.BufferGeometry();
  const starCount = 220;
  const starPos = new Float32Array(starCount * 3);
  for (let i = 0; i < starCount * 3; i++) starPos[i] = (Math.random() - 0.5) * 24;
  starGeo.setAttribute('position', new THREE.BufferAttribute(starPos, 3));
  const stars = new THREE.Points(starGeo, new THREE.PointsMaterial({ color: 0x334066, size: 0.035 }));
  scene.add(stars);

  // Interaction: drag to rotate
  let isDragging = false;
  let prevX = 0, prevY = 0;
  let rotVelX = 0, rotVelY = 0.0022;
  let targetRotX = 0.15, targetRotY = 0;

  const onDown = (x, y) => { isDragging = true; prevX = x; prevY = y; };
  const onMove = (x, y) => {
    if (!isDragging) return;
    const dx = x - prevX, dy = y - prevY;
    rotVelY = dx * 0.005;
    rotVelX = dy * 0.005;
    targetRotY += rotVelY;
    targetRotX += rotVelX;
    prevX = x; prevY = y;
  };
  const onUp = () => { isDragging = false; };

  canvas.addEventListener('mousedown', e => onDown(e.clientX, e.clientY));
  window.addEventListener('mousemove', e => onMove(e.clientX, e.clientY));
  window.addEventListener('mouseup', onUp);
  canvas.addEventListener('touchstart', e => { const t = e.touches[0]; onDown(t.clientX, t.clientY); }, { passive: true });
  canvas.addEventListener('touchmove', e => { const t = e.touches[0]; onMove(t.clientX, t.clientY); }, { passive: true });
  canvas.addEventListener('touchend', onUp);

  window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  });

  let t = 0;
  function animate(){
    requestAnimationFrame(animate);
    t += 0.01;

    if (!isDragging){
      // gentle autorotate + inertia decay
      targetRotY += reduceMotion ? 0 : 0.0016;
      rotVelX *= 0.94;
      rotVelY *= 0.94;
      targetRotX += rotVelX;
      targetRotY += rotVelY;
    }

    group.rotation.x += (targetRotX - group.rotation.x) * 0.08;
    group.rotation.y += (targetRotY - group.rotation.y) * 0.08;

    hub.rotation.y += 0.003;
    hub.rotation.x += 0.0015;
    hubCore.scale.setScalar(1 + Math.sin(t * 1.6) * 0.08);

    linesMat.forEach((m, i) => { m.opacity = 0.22 + 0.18 * Math.sin(t * 1.2 + i); });

    stars.rotation.y += 0.0003;

    renderer.render(scene, camera);
  }
  animate();
})();
</script>
</body>
</html>
