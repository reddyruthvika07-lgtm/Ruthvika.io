# Ruthvika.io
Personal brand website in building, available to edit. 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Ruthvika Reddy Munnangi | Operations, Analytics and Entrepreneurship</title>
<!-- EDIT: one-sentence summary that shows in Google results -->
<meta name="description" content="Computational Business Analytics student at Mahindra University building a career in operations, analytics and entrepreneurship.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,700;12..96,800&family=Instrument+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --black:#000; --coal:#0e0e0e; --line:#2a2620; --text:#ece6d8; --mute:#9a9385;
  --gold:#d4b36a; --gold-hi:#fff4d2; --gold-lo:#8a7442;
  --shine:linear-gradient(110deg,#8a7442 0%,#f3e3b3 20%,#fffaf0 36%,#c9a45c 52%,#f3e3b3 72%,#8a7442 100%);
  --display:"Bricolage Grotesque","Helvetica Neue",Arial,sans-serif;
  --body:"Instrument Sans","Helvetica Neue",Arial,sans-serif;
}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth;scroll-padding-top:72px}
body{background:var(--black);color:var(--text);font:400 17px/1.65 var(--body);-webkit-font-smoothing:antialiased}
a{color:inherit}
:focus-visible{outline:2px solid var(--gold);outline-offset:3px}
.wrap{max-width:1080px;margin:0 auto;padding:0 24px}
.shine{background:var(--shine);background-size:250% 100%;-webkit-background-clip:text;background-clip:text;color:transparent}

/* nav */
header{position:sticky;top:0;z-index:10;background:rgba(0,0,0,.82);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
nav{display:flex;justify-content:space-between;align-items:center;height:64px}
.logo{font:800 20px var(--display);text-decoration:none;letter-spacing:.02em}
nav ul{display:flex;gap:26px;list-style:none;padding:0}
nav ul a{text-decoration:none;color:var(--mute);font-size:15px;transition:color .2s}
nav ul a:hover{color:var(--gold-hi)}

/* hero */
.hero{display:grid;grid-template-columns:1.25fr .75fr;gap:56px;align-items:center;padding:88px 0 96px}
.hero h1{font:800 clamp(46px,8vw,96px)/.98 var(--display);letter-spacing:-.035em;animation:sweep 2.6s .3s cubic-bezier(.4,0,.2,1) both}
@keyframes sweep{from{background-position:100% 0}to{background-position:0 0}}
.hero p.lead{margin:26px 0 34px;max-width:46ch;font-size:19px;color:var(--text)}
.btns{display:flex;gap:14px;flex-wrap:wrap}
.btn{padding:13px 26px;border-radius:999px;text-decoration:none;font-weight:600;font-size:15px;border:1px solid var(--gold);transition:transform .2s,box-shadow .2s}
.btn.fill{background:var(--shine);background-size:200% 100%;color:#1a1305;border-color:transparent}
.btn:hover{transform:translateY(-2px);box-shadow:0 8px 28px rgba(212,179,106,.28)}
.btn.fill:hover{background-position:100% 0}

/* photo slots */
.photo{position:relative;margin:0;overflow:hidden;background:var(--coal);border:1px solid var(--gold-lo)}
.photo img{display:block;width:100%;height:100%;object-fit:cover}
.photo figcaption{display:none}
.photo.empty{display:grid;place-items:center;text-align:center;padding:20px;border-style:dashed;color:var(--gold)}
.photo.empty figcaption{display:block;font-size:14px;line-height:1.5}
.portrait{aspect-ratio:4/5;border-radius:200px 200px 16px 16px;box-shadow:0 0 0 6px #000,0 0 0 7px var(--gold-lo),0 30px 80px rgba(212,179,106,.12)}
.wide{aspect-ratio:16/10;border-radius:14px}
.sq{aspect-ratio:1;border-radius:14px}

/* sections */
section{padding:84px 0;border-top:1px solid var(--line)}
h2{font:800 clamp(32px,5vw,52px)/1.05 var(--display);letter-spacing:-.025em;margin-bottom:12px}
.sub{color:var(--mute);max-width:56ch;margin-bottom:46px}
h3{font:700 21px/1.25 var(--display);margin-bottom:4px}
.meta{color:var(--mute);font-size:14.5px}
.about{display:grid;grid-template-columns:.8fr 1.2fr;gap:56px;align-items:start}
.about p+p{margin-top:16px}
.facts{display:flex;gap:44px;flex-wrap:wrap;margin-top:30px}
.facts b{display:block;font:800 34px var(--display)}
.facts span{color:var(--mute);font-size:14.5px}

/* rows with pointer shine */
.row{position:relative;display:grid;grid-template-columns:200px 1fr;gap:28px;padding:26px 22px;border-top:1px solid var(--line);overflow:hidden}
.row:last-child{border-bottom:1px solid var(--line)}
.row::before,.tile::before{content:"";position:absolute;inset:0;pointer-events:none;opacity:0;transition:opacity .25s;background:radial-gradient(360px circle at var(--mx,50%) var(--my,50%),rgba(255,244,210,.11),transparent 60%)}
.row:hover::before,.tile:hover::before{opacity:1}
.row ul{margin:10px 0 0 18px;color:var(--text)}
.row li::marker{color:var(--gold)}
.tag{display:inline-block;margin:10px 8px 0 0;padding:3px 12px;border:1px solid var(--line);border-radius:99px;font-size:13px;color:var(--mute)}
.row a.more{color:var(--gold);font-size:14.5px;display:inline-block;margin-top:10px}

.timeline{border-left:1px solid var(--gold-lo);margin-left:6px}
.timeline .row{grid-template-columns:200px 1fr;border:0;padding:0 0 34px 30px;overflow:visible}
.timeline .row::after{content:"";position:absolute;left:-5px;top:8px;width:9px;height:9px;border-radius:50%;background:var(--gold);box-shadow:0 0 14px var(--gold)}
.timeline .row::before{display:none}

.tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:18px}
.tile{position:relative;overflow:hidden;padding:26px;border:1px solid var(--line);border-radius:18px;background:var(--coal)}
.tile p{color:var(--mute);margin-top:8px;font-size:16px}
.tile.big{border-color:var(--gold-lo)}

.skills{display:flex;flex-wrap:wrap;gap:10px}
.skills span{padding:7px 16px;border:1px solid var(--gold-lo);border-radius:99px;font-size:15px}
.gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}

/* fill-in boxes: delete these once you add real content */
.todo{border:1px dashed var(--gold-lo);border-radius:14px;padding:20px 24px;color:var(--gold);font-size:15px;margin-top:22px}
.todo b{color:var(--gold-hi)}

footer{padding:90px 0 60px;border-top:1px solid var(--line);text-align:center}
footer h2{margin-bottom:18px}
footer p{color:var(--mute);margin-bottom:30px}
.links{display:flex;gap:26px;justify-content:center;margin-top:36px;flex-wrap:wrap}
.links a{color:var(--mute);text-decoration:none;border-bottom:1px solid var(--line)}
.links a:hover{color:var(--gold-hi);border-color:var(--gold)}
small{display:block;margin-top:56px;color:#5d584d;font-size:13px}

@media(max-width:800px){
  nav ul{display:none}
  .hero,.about{grid-template-columns:1fr;gap:36px}
  .hero{padding-top:48px}
  .portrait{max-width:320px}
  .row,.timeline .row{grid-template-columns:1fr;gap:6px}
  .gallery{grid-template-columns:1fr}
}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>

<header><div class="wrap"><nav>
  <a class="logo shine" href="#top">Ruthvika</a>
  <ul>
    <li><a href="#about">About</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#ventures">Ventures</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav></div></header>

<main id="top">

<!-- HERO -->
<div class="wrap hero">
  <div>
    <h1 class="shine">Ruthvika Reddy Munnangi</h1>
    <!-- EDIT: your headline sentence. Say what you do and who it helps. -->
    <p class="lead">I run events, teams and numbers. Computational Business Analytics student at Mahindra University, building toward a career in operations and analytics.</p>
    <div class="btns">
      <a class="btn fill" href="#contact">Work with me</a>
      <!-- EDIT: upload your resume PDF to the repo and keep this filename -->
      <a class="btn" href="resume.pdf" download>Download resume</a>
    </div>
  </div>
  <!-- PHOTO 1: main portrait (4:5 vertical). File: images/portrait.jpg -->
  <figure class="photo portrait">
    <img src="images/portrait.jpg" alt="Portrait of Ruthvika Reddy Munnangi" onerror="this.parentElement.classList.add('empty')">
    <figcaption>Add your portrait<br>images/portrait.jpg<br>(vertical, face in upper half)</figcaption>
  </figure>
</div>

<!-- ABOUT -->
<section id="about"><div class="wrap about">
  <!-- PHOTO 2: candid or working photo. File: images/about.jpg -->
  <figure class="photo sq">
    <img src="images/about.jpg" alt="Ruthvika at work" onerror="this.parentElement.classList.add('empty')">
    <figcaption>Add a candid photo<br>images/about.jpg<br>(you running an event or presenting)</figcaption>
  </figure>
  <div>
    <h2>About</h2>
    <!-- EDIT: replace with your own words, in first person. Keep it to 3 short paragraphs. -->
    <p>I am an undergraduate in Computational Business Analytics, graduating in 2028. Across school, university and startup settings, I have led planning, vendor coordination and ground operations for events and teams.</p>
    <p>I work with MS Excel, Tableau, MySQL and Python, and I am drawn to the place where operations and data meet: making a process run smoother and proving it with numbers.</p>
    <div class="facts">
      <div><b class="shine">9.51</b><span>CGPA, year 1</span></div>
      <div><b class="shine">120+</b><span>members led in Toastmasters</span></div>
      <!-- EDIT: add a third number you are proud of -->
      <div><b class="shine">2028</b><span>graduation year</span></div>
    </div>
    <div class="todo"><b>Add here:</b> a short story of why operations and entrepreneurship interest you, and what kind of work you are looking for (internships, freelance projects, collaborations).</div>
  </div>
</div></section>

<!-- WHAT I DO -->
<section id="services"><div class="wrap">
  <h2>What I can help with</h2>
  <p class="sub">Operations support for student ventures, events and early-stage teams.</p>
  <!-- EDIT: rewrite these to match the services you want to offer as a freelancer -->
  <div class="row"><h3>Event and logistics operations</h3><p>Run-of-show planning, vendor and hotel coordination, speaker handling, attendee flow and on-ground execution.</p></div>
  <div class="row"><h3>Process and data analysis</h3><p>Excel modelling, Tableau dashboards and sales analysis that turn raw numbers into decisions.</p></div>
  <div class="row"><h3>Finance and sponsorship coordination</h3><p>Budgets, procurement, vendor negotiation and sponsor outreach for events and small ventures.</p></div>
  <div class="todo"><b>Add here:</b> pricing or engagement style (per project, hourly), turnaround time, and a booking link (Calendly or email).</div>
</div></section>

<!-- EXPERIENCE -->
<section id="work"><div class="wrap">
  <h2>Experience</h2>
  <p class="sub">Leadership roles in operations, events and coordination.</p>
  <div class="timeline">
    <div class="row"><div><h3>Present</h3><span class="meta">Aug 2025 onward</span></div><div><h3>Head of Logistics</h3><span class="meta">Apex PMI Club, Mahindra University</span><p>Leading ideation, planning, operations and execution of the club's events and activities.</p></div></div>
    <div class="row"><div><h3>2025 to 2026</h3><span class="meta">Sep 2025 to Aug 2026</span></div><div><h3>Head of Events</h3><span class="meta">Institution's Innovation Council, Mahindra University</span><ul><li>Planned and ran speaker talks with startup co-founders, including the Co-Founder of CityFlo.</li><li>Delivered the council activities mandated by the Ministry of Education.</li></ul></div></div>
    <div class="row"><div><h3>2025 to 2026</h3><span class="meta">Sep 2025 to Jan 2026</span></div><div><h3>Coordinator</h3><span class="meta">TEDxMahindraUniversity, Edition 4</span><ul><li>Point of contact for speakers; coordinated menus with the guest hotel team.</li><li>Handled ground operations, attendee kit movement, scheduling and photo-position planning.</li><li>Grew social media following by about 60 people in one week.</li></ul></div></div>
    <div class="row"><div><h3>2025 to 2026</h3><span class="meta">Aug 2025 to Jun 2026</span></div><div><h3>Class Representative</h3><span class="meta">Mahindra University</span><p>Ran daily updates through WhatsApp, Microsoft Calendar and announcements; kept records in Forms, Excel, Sheets, Tally and Outlook.</p></div></div>
    <div class="row"><div><h3>2024</h3><span class="meta">July 2024</span></div><div><h3>Apprentice</h3><span class="meta">Hoshin Kanri Analytics</span><p>Applied linear regression in Excel to see how data analysis and optimisation work in real businesses.</p></div></div>
  </div>
  <div class="todo"><b>Add here:</b> one result per role (numbers like attendance, budget, turnout) and a testimonial from a mentor or team lead.</div>
</div></section>

<!-- ENTREPRENEURSHIP -->
<section id="ventures"><div class="wrap">
  <h2>Entrepreneurship and leadership</h2>
  <p class="sub">Running money, vendors and teams before university.</p>
  <div class="tiles">
    <div class="tile big"><h3>British Council Business Enterprise Challenge</h3><span class="meta">Finance and Operations Lead, 2023 to 2024</span><p>Managed finances, raw material procurement and vendor negotiations for the team's seasonal food business.</p></div>
    <div class="tile"><h3>International Inter Firm Business Meet</h3><span class="meta">Conference Head, 13th edition</span><p>Raised attendance by 10%, secured cash-prize sponsors and organised a founders' panel.</p></div>
    <div class="tile"><h3>Toastmasters Gavel Club, DPS Nacharam</h3><span class="meta">President, 2024 to 2025</span><p>Led 7 officers and 120 members; managed relations with Toastmasters US and Hyderabad clubs.</p></div>
    <div class="tile"><h3>Pratirodha</h3><span class="meta">Finance Head</span><p>Managed sponsorships for awareness workshops around Hyderabad.</p></div>
    <div class="tile"><h3>Young Entrepreneurs' Bootcamp</h3><span class="meta">BITS Pilani, 2024 to 25</span><p>Entrepreneurship programme participant.</p></div>
    <!-- EDIT: replace with your own business idea or venture -->
    <div class="tile" style="border-style:dashed;border-color:var(--gold-lo)"><h3 class="shine">Your venture here</h3><p>Add the idea you are building: the problem, who it is for, and where it stands today.</p></div>
  </div>
</div></section>

<!-- PROJECTS -->
<section id="projects"><div class="wrap">
  <h2>Projects and case work</h2>
  <p class="sub">Analysis, modelling and strategy work from coursework and competitions.</p>
  <!-- EDIT: add a link to each project (PDF, Tableau Public, GitHub) by replacing href="#" -->
  <div class="row"><div><h3>Global Electronics Sales</h3><span class="meta">Aug to Sep 2026</span></div><div><p>Studied global electronics sales performance in Tableau and answered key business questions from the data.</p><span class="tag">Tableau</span><span class="tag">Dashboards</span><br><a class="more" href="#">Add dashboard link</a></div></div>
  <div class="row"><div><h3>Medheal Pharmacy</h3><span class="meta">Apr to Jun 2026</span></div><div><p>Modelled pharmacy sales performance in MS Excel.</p><span class="tag">Excel</span><span class="tag">Modelling</span><br><a class="more" href="#">Add summary or file</a></div></div>
  <div class="row"><div><h3>StandOut Hotels Expansion</h3><span class="meta">May 2026</span></div><div><p>Built an expansion strategy for the National Case Summit hosted by NALSAR University of Law.</p><span class="tag">Strategy</span><span class="tag">Case competition</span><br><a class="more" href="#">Add deck link</a></div></div>
  <div class="row"><div><h3>Aether Energy Analysis</h3><span class="meta">Jan 2026</span></div><div><p>Analysed capital structure, revenue and financial performance to support a decision.</p><span class="tag">Finance</span></div></div>
  <div class="row"><div><h3>LMS Database Design</h3><span class="meta">Oct to Dec 2025</span></div><div><p>Designed a database for a learning management system.</p><span class="tag">MySQL</span><span class="tag">Information systems</span></div></div>
  <div class="row"><div><h3>Germany Training Module</h3><span class="meta">Oct to Dec 2025</span></div><div><p>Developed a corporate-visit training module on German culture, traditions and celebrations.</p><span class="tag">Business communication</span></div></div>
  <div class="todo"><b>Add here:</b> your best project as a full case study: the problem, what you did, the result, and a screenshot of the chart or model.</div>
</div></section>

<!-- SKILLS + RECOGNITION -->
<section id="skills"><div class="wrap">
  <h2>Skills and recognition</h2>
  <p class="sub">Tools I use and credentials I have earned.</p>
  <div class="skills">
    <span>Excel and regression</span><span>Tableau</span><span>MySQL</span><span>Python</span><span>Canva</span><span>Information systems</span><span>Event management</span><span>Vendor management</span><span>Content writing</span><span>Problem solving</span>
  </div>
  <div style="margin-top:44px">
    <div class="row"><h3>Certifications</h3><div><p>McKinsey Forward Learning Program (2026), a 10-week programme. Young Entrepreneurs' Bootcamp, BITS Pilani (2024 to 25).</p></div></div>
    <div class="row"><h3>Awards</h3><div><p>Outstanding Delegate, IMF Committee, ICFAI Conference of Nations MUN (2024). International Commerce Olympiad: School Rank 1, Zonal Rank 3, International Rank 144 (2025). Green Olympiad Merit, TERI.</p></div></div>
    <div class="row"><h3>Published</h3><div><p>Author of the poetry book "The Evolution of My Credos".</p></div></div>
    <div class="row"><h3>Volunteering</h3><div><p>PRAMAAN International Conference (registrations, guest point of contact). OXFAM India YLAC (gender equality and casteism awareness).</p></div></div>
  </div>
</div></section>

<!-- GALLERY -->
<section id="gallery"><div class="wrap">
  <h2>In action</h2>
  <p class="sub">Photos of events, talks and teams show your work faster than text can.</p>
  <div class="gallery">
    <!-- PHOTOS 3 to 5: images/event1.jpg, event2.jpg, event3.jpg -->
    <figure class="photo wide"><img src="images/event1.jpg" alt="TEDxMahindraUniversity event" onerror="this.parentElement.classList.add('empty')"><figcaption>Add event photo<br>images/event1.jpg<br>(TEDx or a speaker session)</figcaption></figure>
    <figure class="photo wide"><img src="images/event2.jpg" alt="Leading a team or event" onerror="this.parentElement.classList.add('empty')"><figcaption>Add team photo<br>images/event2.jpg<br>(you with your team)</figcaption></figure>
    <figure class="photo wide"><img src="images/event3.jpg" alt="Speaking or presenting" onerror="this.parentElement.classList.add('empty')"><figcaption>Add speaking photo<br>images/event3.jpg<br>(Toastmasters, MUN or case competition)</figcaption></figure>
  </div>
</div></section>

</main>

<footer id="contact"><div class="wrap">
  <h2 class="shine">Let's work together</h2>
  <!-- EDIT: say what you want people to contact you for -->
  <p>Open to internships, freelance operations projects and collaborations.</p>
  <a class="btn fill" href="mailto:reddyruthvika.07@gmail.com">reddyruthvika.07@gmail.com</a>
  <div class="links">
    <!-- EDIT: paste your real profile links -->
    <a href="#">LinkedIn</a>
    <a href="#">Instagram</a>
    <a href="#">GitHub</a>
  </div>
  <small>&copy; 2026 Ruthvika Reddy Munnangi</small>
</div></footer>

<script>
// pointer-following shine on rows and tiles
document.querySelectorAll('.row,.tile').forEach(function(el){
  el.addEventListener('pointermove',function(e){
    var r=el.getBoundingClientRect();
    el.style.setProperty('--mx',(e.clientX-r.left)+'px');
    el.style.setProperty('--my',(e.clientY-r.top)+'px');
  });
});
</script>
</body>
</html>
