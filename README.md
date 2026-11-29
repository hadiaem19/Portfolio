<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NUST — National University of Sciences and Technology</title>
<link href="https://fonts.googleapis.com/css2?family=Michroma&family=Share+Tech+Mono&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#070a14; --glass:rgba(24,30,56,.55); --line:rgba(190,205,255,.22);
  --silver:#e6ebfa; --mute:#97a3c4; --cyan:#7fe3ff; --violet:#b79bff; --pink:#ff8be6; --lime:#cfff5e;
  --holo:linear-gradient(120deg,#7fe3ff 0%,#b79bff 30%,#ff8be6 58%,#ffe9a8 80%,#cfff5e 100%);
  --wide:'Michroma','Eurostile','Arial Black',sans-serif;
  --mono:'Share Tech Mono','Courier New',monospace;
  --text:'Inter','Segoe UI',Arial,sans-serif;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0; background:var(--bg); color:var(--silver); font:17px/1.65 var(--text); overflow-x:hidden}

/* drifting colour glow behind everything */
body::before{content:""; position:fixed; inset:-20%; z-index:-1;
  background:
    radial-gradient(500px 400px at 15% 20%,rgba(183,155,255,.28),transparent 70%),
    radial-gradient(550px 450px at 85% 30%,rgba(127,227,255,.22),transparent 70%),
    radial-gradient(500px 400px at 60% 85%,rgba(255,139,230,.20),transparent 70%);
  animation:drift 22s ease-in-out infinite alternate}
@keyframes drift{to{transform:translate(4%,3%) scale(1.08)}}
a{color:inherit}
:focus-visible{outline:2px solid var(--cyan); outline-offset:3px}
.wrap{max-width:1060px; margin:0 auto; padding:0 22px}

/* nav */
nav{position:sticky; top:0; z-index:20; backdrop-filter:blur(16px); background:rgba(7,10,20,.7); border-bottom:1px solid var(--line)}
nav .wrap{display:flex; align-items:center; gap:24px; height:58px; flex-wrap:wrap}
nav b{font-family:var(--wide); font-size:15px; letter-spacing:.22em; margin-right:auto;
  background:var(--holo); -webkit-background-clip:text; background-clip:text; color:transparent}
nav a{font-family:var(--mono); font-size:14px; color:var(--mute); text-decoration:none; transition:color .2s}
nav a:hover{color:#fff}

/* hero */
.hero{padding:80px 0 70px}
.hero .wrap{display:grid; grid-template-columns:1.1fr .9fr; gap:30px; align-items:center}
.eyebrow{display:inline-block; font-family:var(--mono); font-size:14px; letter-spacing:.14em; color:var(--lime);
  padding:6px 14px; border:1px solid rgba(207,255,94,.4); border-radius:99px; margin:0 0 22px; background:rgba(207,255,94,.07)}
h1{font-family:var(--wide); font-weight:400; margin:0; line-height:1; font-size:clamp(70px,13vw,150px); letter-spacing:.03em;
  background:linear-gradient(180deg,#fff 0%,#d9e2f8 36%,#7c8bb0 50%,#eef2ff 58%,#a9b8dc 100%);
  -webkit-background-clip:text; background-clip:text; color:transparent;
  filter:drop-shadow(0 8px 30px rgba(183,155,255,.35))}
.hero h2{font-family:var(--wide); font-weight:400; font-size:clamp(12px,1.9vw,17px); letter-spacing:.15em; line-height:1.6; margin:20px 0 12px}
.hero p.lead{max-width:44ch; color:var(--mute); margin:0}
.btns{display:flex; gap:12px; margin-top:30px; flex-wrap:wrap}
.btn{font-family:var(--mono); font-size:15px; text-decoration:none; padding:12px 24px; border-radius:99px; border:1px solid var(--line);
  background:rgba(255,255,255,.06); color:var(--silver); transition:.25s}
.btn.hot{background:var(--holo); color:#14122e; border:0; font-weight:700; background-size:150% 100%}
.btn:hover{transform:translateY(-2px); box-shadow:0 8px 30px rgba(183,155,255,.4); background-position:100% 0}

/* orb */
.orbwrap{position:relative; aspect-ratio:1; max-width:420px; width:100%; justify-self:center}
.orb{position:absolute; inset:12%; border-radius:50%;
  background:
    radial-gradient(circle at 32% 26%,rgba(255,255,255,.95) 0 6%,rgba(255,255,255,.25) 14%,transparent 30%),
    conic-gradient(from 20deg,#7fe3ff,#b79bff,#ff8be6,#ffe9a8,#cfff5e,#7fe3ff);
  box-shadow:0 0 80px rgba(183,155,255,.55), inset -30px -40px 70px rgba(10,6,40,.55);
  animation:float 6s ease-in-out infinite}
.ring{position:absolute; inset:0; border-radius:50%; border:1.5px solid rgba(190,205,255,.45); transform:rotateX(72deg) rotateZ(0); animation:spin 14s linear infinite}
.ring.two{inset:-4%; border-style:dashed; border-color:rgba(127,227,255,.4); transform:rotateX(72deg) rotateY(18deg); animation-duration:22s; animation-direction:reverse}
@keyframes spin{to{transform:rotateX(72deg) rotateZ(360deg)}}
@keyframes float{50%{transform:translateY(-14px)}}
.chip{position:absolute; font-family:var(--mono); font-size:13px; padding:8px 14px; border-radius:12px;
  background:rgba(20,26,52,.7); backdrop-filter:blur(10px); border:1px solid var(--line); box-shadow:0 6px 24px rgba(0,0,0,.4)}
.chip b{display:block; font-family:var(--wide); font-weight:400; font-size:15px; color:#fff}
.chip.a{left:-4%; top:18%} .chip.b{right:-2%; top:46%} .chip.c{left:6%; bottom:6%}

/* strip - static */
.strip{overflow:hidden; border-block:1px solid var(--line); background:rgba(255,255,255,.03); white-space:nowrap}
.strip span{display:inline-block; padding:12px 0; font-family:var(--mono); font-size:14px; letter-spacing:.14em; color:var(--mute)}

/* sections */
main{padding-top:70px}
section{margin:0 0 70px; scroll-margin-top:80px}
.label{font-family:var(--mono); font-size:14px; letter-spacing:.16em; margin:0 0 8px;
  background:var(--holo); -webkit-background-clip:text; background-clip:text; color:transparent; display:inline-block}
h3{font-family:var(--wide); font-weight:400; font-size:clamp(22px,3.8vw,34px); letter-spacing:.05em; margin:0 0 22px; line-height:1.2}
p{margin:0 0 14px; max-width:66ch}
.mute{color:var(--mute)}

/* gradient-border glass card */
.card{position:relative; border-radius:20px; padding:30px; background:var(--glass); backdrop-filter:blur(10px);
  border:1px solid transparent;
  background:linear-gradient(var(--glass),var(--glass)) padding-box, linear-gradient(135deg,rgba(127,227,255,.6),rgba(183,155,255,.15) 40%,rgba(255,139,230,.5)) border-box}

/* about */
.about{display:block}
.stats{display:grid; grid-template-columns:1fr 1fr; gap:14px}
.stat{border-radius:18px; padding:20px 16px; background:linear-gradient(160deg,rgba(255,255,255,.12),rgba(255,255,255,.02)); border:1px solid var(--line); transition:.3s}
.stat:hover{transform:translateY(-4px); border-color:var(--cyan); box-shadow:0 10px 30px rgba(127,227,255,.2)}
.stat strong{display:block; font-family:var(--wide); font-weight:400; font-size:clamp(20px,3vw,28px);
  background:var(--holo); -webkit-background-clip:text; background-clip:text; color:transparent}
.stat span{font-family:var(--mono); font-size:13px; color:var(--mute)}

/* why */
.why{display:grid; grid-template-columns:repeat(3,1fr); gap:16px; list-style:none; margin:0; padding:0}
.why li{padding:22px; border-radius:18px; background:var(--glass); border:1px solid var(--line); transition:.3s}
.why li:hover{transform:translateY(-5px); border-color:var(--violet)}
.why i{display:grid; place-items:center; width:38px; height:38px; margin-bottom:12px; border-radius:12px; font-style:normal;
  font-family:var(--wide); font-size:14px; color:#14122e; background:var(--holo)}
.why b{display:block; color:#fff; font-weight:600; margin-bottom:4px}
.why span{color:var(--mute); font-size:15px; line-height:1.5; display:block}

/* schools */
.tiles{display:grid; grid-template-columns:repeat(4,1fr); gap:14px}
.tile{font:inherit; cursor:pointer; text-align:left; padding:20px 18px; border-radius:18px; color:var(--silver);
  background:var(--glass); border:1px solid var(--line); transition:.3s; position:relative; overflow:hidden}
.tile::after{content:""; position:absolute; width:120px; height:120px; right:-40px; top:-40px; border-radius:50%;
  background:var(--holo); opacity:.25; filter:blur(18px); transition:.3s}
.tile strong{display:block; font-family:var(--wide); font-weight:400; font-size:18px; letter-spacing:.06em}
.tile span{font-family:var(--mono); font-size:13px; color:var(--mute)}
.tile:hover{transform:translateY(-4px); border-color:var(--cyan)}
.tile:hover::after,.tile[aria-pressed="true"]::after{opacity:.7}
.tile[aria-pressed="true"]{border-color:var(--pink); box-shadow:0 0 30px rgba(255,139,230,.25)}
.detail{margin-top:18px; padding:24px 26px; border-radius:18px; background:rgba(255,255,255,.05); border:1px dashed var(--line); min-height:96px}
.detail h4{font-family:var(--wide); font-weight:400; font-size:clamp(16px,2.4vw,21px); margin:0 0 6px; letter-spacing:.04em}
.detail .tag{font-family:var(--mono); color:var(--lime); font-size:15px}

/* admissions timeline */
.steps{list-style:none; margin:0 0 22px; padding:0 0 0 6px; position:relative}
.steps::before{content:""; position:absolute; left:21px; top:14px; bottom:14px; width:2px; background:var(--line)}
.steps li{position:relative; display:flex; gap:18px; align-items:center; padding:11px 14px 11px 0; cursor:pointer; border-radius:12px; transition:.2s}
.steps li:hover{background:rgba(255,255,255,.04)}
.steps li::before{content:attr(data-n); flex:none; z-index:1; width:32px; height:32px; display:grid; place-items:center; border-radius:50%;
  font-family:var(--mono); font-size:14px; background:var(--bg); border:2px solid var(--violet); transition:.3s}
.steps li.done{color:var(--mute)}
.steps li.done::before{content:"✓"; background:var(--holo); border-color:transparent; color:#14122e; font-weight:700; box-shadow:0 0 18px rgba(183,155,255,.7)}
.track{height:10px; border-radius:99px; background:rgba(190,205,255,.14); overflow:hidden}
.track div{height:100%; width:0; border-radius:99px; background:var(--holo); transition:width .5s; box-shadow:0 0 16px rgba(183,155,255,.8)}
.pct{font-family:var(--mono); font-size:14px; color:var(--mute); margin:10px 0 0}

/* campus */
.cols{display:grid; grid-template-columns:repeat(3,1fr); gap:16px}
.col{border-radius:18px; padding:24px; background:var(--glass); border:1px solid var(--line); border-top:3px solid var(--cyan)}
.col:nth-child(2){border-top-color:var(--pink)} .col:nth-child(3){border-top-color:var(--lime)}
.col h4{font-family:var(--wide); font-weight:400; font-size:15px; letter-spacing:.12em; margin:0 0 14px}
.col ul{list-style:none; margin:0; padding:0; display:flex; flex-wrap:wrap; gap:8px}
.col li{font-family:var(--mono); font-size:14px; padding:6px 14px; border-radius:99px; background:rgba(255,255,255,.07); border:1px solid var(--line)}

/* table */
.tw{overflow-x:auto}
table{width:100%; border-collapse:separate; border-spacing:0 8px; min-width:520px}
th{font-family:var(--mono); font-weight:400; font-size:14px; letter-spacing:.12em; color:var(--cyan); text-align:left; padding:4px 18px}
td{padding:16px 18px; background:rgba(255,255,255,.05); vertical-align:top}
td:first-child{border-radius:14px 0 0 14px; color:#fff; font-weight:600; white-space:nowrap}
td:last-child{border-radius:0 14px 14px 0}

/* faq */
details{border-radius:14px; background:var(--glass); border:1px solid var(--line); margin-bottom:10px; padding:2px 20px; transition:.2s}
details[open]{border-color:var(--violet)}
summary{cursor:pointer; padding:15px 0; list-style:none; display:flex; justify-content:space-between; gap:16px; color:#fff; font-weight:500}
summary::after{content:"+"; font-family:var(--mono); color:var(--cyan); font-size:22px; line-height:1}
details[open] summary::after{content:"–"}
details p{color:var(--mute)}

/* contact */
.contact{text-align:center; padding:50px 24px; border-radius:24px; position:relative; overflow:hidden;
  background:linear-gradient(135deg,rgba(127,227,255,.18),rgba(183,155,255,.22),rgba(255,139,230,.18)); border:1px solid var(--line)}
.contact p{margin-inline:auto}

footer{border-top:1px solid var(--line); padding:26px 0 40px; font-family:var(--mono); font-size:14px; color:var(--mute); text-align:center}

@media (max-width:820px){
  .hero{padding:50px 0}
  .hero .wrap{grid-template-columns:1fr}
  .orbwrap{max-width:300px}
  .about,.why,.cols{grid-template-columns:1fr}
  .tiles{grid-template-columns:1fr 1fr}
  nav .wrap{height:auto; padding:10px 22px; gap:14px}
}
@media (prefers-reduced-motion:reduce){*{animation:none!important; transition:none!important}}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <b>NUST</b>
    <a href="#about">About</a><a href="#schools">Schools</a><a href="#admissions">Admissions</a>
    <a href="#life">Campus Life</a><a href="#faq">FAQ</a><a href="#contact">Contact</a>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div>
      <span class="eyebrow">ISLAMABAD, PAKISTAN / EST. 1991</span>
      <h1>NUST</h1>
      <h2>NATIONAL UNIVERSITY OF SCIENCES AND TECHNOLOGY</h2>
      <p class="lead">Excellence in education, research, and innovation.</p>
      <div class="btns">
        <a class="btn hot" href="#admissions">How to apply</a>
        <a class="btn" href="#schools">Browse schools</a>
      </div>
    </div>
    <div class="orbwrap" aria-hidden="true">
      <div class="ring"></div><div class="ring two"></div>
      <div class="orb"></div>
      <div class="chip a"><b>1991</b>Established</div>
      <div class="chip b"><b>8+</b>Schools</div>
      <div class="chip c"><b>H-12</b>Islamabad</div>
    </div>
  </div>
</header>

<div class="strip" aria-hidden="true"><span>ENGINEERING ✦ COMPUTING ✦ BUSINESS ✦ ARCHITECTURE ✦ SOCIAL SCIENCES ✦ NATURAL SCIENCES ✦ BIOSCIENCES ✦ RESEARCH ✦ INNOVATION ✦ ENGINEERING ✦ COMPUTING ✦ BUSINESS ✦ ARCHITECTURE ✦ SOCIAL SCIENCES ✦ NATURAL SCIENCES ✦ BIOSCIENCES ✦ RESEARCH ✦ INNOVATION ✦ </span></div>

<main class="wrap">

  <section id="about">
    <div class="about">
      <div class="card">
        <p class="label">ABOUT</p>
        <h3>The university</h3>
        <p>The <b>National University of Sciences and Technology (NUST)</b> is one of the leading public universities of Pakistan, based in the capital city, Islamabad. Established in 1991, it began with a strong focus on engineering and technology.</p>
        <p>Over the years it has grown into a comprehensive university offering programmes in computing, business, architecture, social sciences, natural sciences, and applied biosciences. The main campus is in sector H-12, Islamabad.</p>
        <p class="mute" style="margin:0">NUST is recognised for its research, its innovation culture, and a student life that extends well beyond the classroom.</p>
      </div>
    </div>
  </section>

  <section>
    <p class="label">WHY NUST</p>
    <h3>Why study here</h3>
    <ul class="why">
      <li><i>01</i><b>Strong academics</b><span>Engineering, computing, business, and the sciences</span></li>
      <li><i>02</i><b>Modern campus</b><span>Classrooms, labs, a library, and hostels</span></li>
      <li><i>03</i><b>Research culture</b><span>Supported by labs and innovation centres</span></li>
      <li><i>04</i><b>Student societies</b><span>Debating, robotics, music, drama, sports, and tech</span></li>
      <li><i>05</i><b>Career support</b><span>Internships, job fairs, and industry links</span></li>
      <li><i>06</i><b>Diverse community</b><span>Students from every province and from abroad</span></li>
    </ul>
  </section>

  <section id="schools">
    <p class="label">SCHOOLS</p>
    <h3>Schools and colleges</h3>
    <div class="tiles" id="tiles"></div>
    <div class="detail" id="detail" aria-live="polite"></div>
  </section>

  <section id="admissions">
    <div class="card">
      <p class="label">ADMISSIONS</p>
      <h3>Admissions procedure</h3>
      <p class="mute">Tick each step as you finish it.</p>
      <ul class="steps" id="steps">
        <li tabindex="0" data-n="1">Visit the <b>official NUST admissions page</b> and read the eligibility criteria</li>
        <li tabindex="0" data-n="2">Create an <b>online account</b></li>
        <li tabindex="0" data-n="3">Complete the <b>application form</b> and upload the required documents</li>
        <li tabindex="0" data-n="4">Pay the <b>application fee</b></li>
        <li tabindex="0" data-n="5">Register for and sit the <b>NUST Entry Test (NET)</b></li>
        <li tabindex="0" data-n="6">Check the published <b>merit list</b></li>
        <li tabindex="0" data-n="7">Confirm your seat and complete <b>enrolment</b></li>
      </ul>
      <div class="track" role="progressbar" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0" id="track"><div id="fill"></div></div>
      <p class="pct" id="pct">0% complete</p>
      <p class="mute" style="margin:14px 0 0;font-size:15px"><i>Dates, fees, and requirements change every year. Please confirm them on the official website.</i></p>
    </div>
  </section>

  <section id="life">
    <p class="label">CAMPUS LIFE</p>
    <h3>Life outside class</h3>
    <div class="cols">
      <div class="col"><h4>SOCIETIES</h4><ul><li>Debating</li><li>Drama</li><li>Music</li><li>Photography</li></ul></div>
      <div class="col"><h4>SPORTS</h4><ul><li>Cricket</li><li>Football</li><li>Basketball</li><li>Badminton</li></ul></div>
      <div class="col"><h4>TECHNOLOGY</h4><ul><li>Robotics</li><li>Coding clubs</li><li>Hackathons</li><li>Project expos</li></ul></div>
    </div>
  </section>

  <section>
    <p class="label">CALENDAR</p>
    <h3>The academic year</h3>
    <div class="tw">
      <table>
        <tr><th>PERIOD</th><th>ACTIVITIES</th></tr>
        <tr><td>Start of semester</td><td>Orientation, course registration, and society recruitment</td></tr>
        <tr><td>Mid semester</td><td>Assignments, quizzes, mid-term examinations, and club events</td></tr>
        <tr><td>Late semester</td><td>Projects, presentations, and final examination preparation</td></tr>
        <tr><td>Break</td><td>Internships, summer courses, and rest</td></tr>
      </table>
    </div>
  </section>

  <section id="faq">
    <p class="label">FAQ</p>
    <h3>Frequently asked questions</h3>
    <details><summary>Is there an entry test?</summary><p>Yes. Most undergraduate programmes use the <b>NUST Entry Test (NET)</b>. Check the official site for the requirements of your programme.</p></details>
    <details><summary>Does NUST have hostels?</summary><p>Yes, the campus offers hostel facilities, but seats are limited, so apply early.</p></details>
    <details><summary>Can first-year students join societies?</summary><p>Yes. Societies recruit at the start of every semester, and first-year students are welcome.</p></details>
    <details><summary>Where can I find current information?</summary><p>Use the <b>official NUST website</b> for fees, deadlines, and programmes, as these change often.</p></details>
  </section>

  <section id="contact">
    <div class="contact">
      <p class="label">CONTACT</p>
      <h3>Find us</h3>
      <p><b>NUST Main Campus</b><br>Sector H-12, Islamabad, Pakistan</p>
      <p class="mute" style="margin-bottom:0">For phone numbers and email addresses, please visit the official website.</p>
    </div>
  </section>

</main>

<footer>
  <div class="wrap">NUST — This is a student practice page, not the official NUST website.</div>
</footer>

<script>
var schools=[
 ["SEECS","School of Electrical Engineering and Computer Science","Computing and electronics"],
 ["SMME","School of Mechanical and Manufacturing Engineering","Mechanical and manufacturing"],
 ["SCEE","School of Civil and Environmental Engineering","Civil and environmental"],
 ["NBS","NUST Business School","Business and management"],
 ["S3H","School of Social Sciences and Humanities","Social sciences and humanities"],
 ["SADA","School of Art, Design and Architecture","Architecture and design"],
 ["SNS","School of Natural Sciences","Mathematics, physics, chemistry"],
 ["ASAB","Atta-ur-Rahman School of Applied Biosciences","Biosciences"]
];
var tiles=document.getElementById('tiles'), detail=document.getElementById('detail');
function show(i){
  tiles.querySelectorAll('.tile').forEach(function(b,j){b.setAttribute('aria-pressed', i===j)});
  detail.innerHTML='<h4>'+schools[i][1]+'</h4><span class="tag">Focus: '+schools[i][2]+'</span>';
}
schools.forEach(function(s,i){
  var b=document.createElement('button');
  b.className='tile'; b.setAttribute('aria-pressed','false');
  b.innerHTML='<strong>'+s[0]+'</strong><span>'+s[2]+'</span>';
  b.onclick=function(){show(i)};
  tiles.appendChild(b);
});
show(0);

var items=document.querySelectorAll('#steps li');
function update(){
  var d=document.querySelectorAll('#steps li.done').length, p=Math.round(d/items.length*100);
  document.getElementById('fill').style.width=p+'%';
  document.getElementById('track').setAttribute('aria-valuenow',p);
  document.getElementById('pct').textContent=p+'% complete'+(p===100?' — you are in.':'');
}
items.forEach(function(li){
  function t(){li.classList.toggle('done'); update();}
  li.addEventListener('click',t);
  li.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();t();}});
});
</script>
</body>
</html>

