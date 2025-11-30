# Raj-Raushan-Yadav-
Kown about Raj lifestyle and explore within
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Raj Yadav — Personal</title>
  <meta name="description" content="Raj Yadav — Lifestyle, fitness & personal updates. Follow on Instagram @yadav._.mr.raj" />
  <meta name="author" content="Raj Yadav" />
  <!--
    Starter single-file website for Raj Yadav
    - Edit the content below (About, Services, Portfolio, Contact)
    - Replace the Instagram URL where indicated
    - To host: upload this file to GitHub Pages / Netlify / Vercel or any static-hosting provider
  -->
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#f97316;--muted:#9aa6b2;color-scheme:dark}
    *{box-sizing:border-box}body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;background:linear-gradient(180deg,#071021 0%,#071b2a 100%);color:#e6eef6;line-height:1.5}
    .container{max-width:980px;margin:36px auto;padding:24px}
    header{display:flex;gap:16px;align-items:center}
    .avatar{width:84px;height:84px;border-radius:14px;background:linear-gradient(135deg,#0ea5a4,#7c3aed);display:flex;align-items:center;justify-content:center;font-weight:700;color:#071021;font-size:22px}
    h1{margin:0;font-size:28px}
    p.lead{color:var(--muted);margin-top:8px}
    nav{margin-left:auto}
    nav a{color:var(--muted);text-decoration:none;margin-left:12px}
    .hero{display:grid;grid-template-columns:1fr;gap:20px;background:rgba(255,255,255,0.02);padding:20px;border-radius:12px;margin-top:18px}
    .buttons{display:flex;gap:12px;margin-top:8px}
    .btn{display:inline-block;padding:10px 14px;border-radius:10px;text-decoration:none;font-weight:600}
    .btn.primary{background:var(--accent);color:#071021}
    .btn.ghost{border:1px solid rgba(255,255,255,0.06);color:inherit}
    section{margin-top:20px}
    .grid-2{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}
    .card{background:rgba(255,255,255,0.02);padding:18px;border-radius:12px}
    footer{margin-top:28px;color:var(--muted);font-size:14px;text-align:center}
    @media(max-width:720px){.grid-2{grid-template-columns:1fr}.avatar{width:64px;height:64px}}
    .links a{display:inline-block;margin-right:12px;text-decoration:none;color:var(--muted)}
    .profile-meta{color:var(--muted);margin-top:8px}
    .small{font-size:14px;color:var(--muted)}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="avatar">RY</div>
      <div>
        <h1>Raj Yadav</h1>
        <div class="profile-meta">Lifestyle • Fitness • Personal Updates</div>
        <p class="lead">Follow my journey on Instagram — tips, reels, and daily updates.</p>
      </div>
      <nav>
        <a href="#about">About</a>
        <a href="#work">Work</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section class="hero card">
        <div style="display:flex;flex-direction:column;gap:6px">
          <strong style="font-size:18px">Hello — I'm Raj 👋</strong>
          <div class="small">Creating short-form fitness & lifestyle content. Based in India.</div>
          <div class="buttons">
            <!-- Replace Instagram URL below with your profile URL -->
            <a class="btn primary" href="https://instagram.com/yadav._.mr.raj" target="_blank" rel="noopener">Follow on Instagram</a>
            <a class="btn ghost" href="#contact">Work with me</a>
          </div>
        </div>
      </section>

      <section id="about" class="grid-2">
        <div class="card">
          <h3>About</h3>
          <p>I'm Raj — I share easy fitness routines, quick lifestyle tips, and day-in-my-life reels. I focus on short practical content people can use daily.</p>
          <p class="small">Tip: keep your Instagram name and this site's title consistent to rank better on Google.</p>
        </div>
        <div class="card">
          <h3>Highlights</h3>
          <ul>
            <li>Daily short videos & reels</li>
            <li>Fitness routines for beginners</li>
            <li>Collabs & brand partnerships</li>
          </ul>
        </div>
      </section>

      <section id="work">
        <div class="card">
          <h3>Featured</h3>
          <p class="small">Add links to 3–6 reel posts or projects here. Example format:</p>
          <ol>
            <li><a href="#" style="color:inherit">Reel: 5-min morning workout</a></li>
            <li><a href="#" style="color:inherit">Guide: Beginner diet tips</a></li>
            <li><a href="#" style="color:inherit">Collab: Brand X transformation</a></li>
          </ol>
        </div>
      </section>

      <section id="contact" class="grid-2">
        <div class="card">
          <h3>Contact</h3>
          <p class="small">For collaborations and enquiries, email: <a href="mailto:hello@yourdomain.com">hello@yourdomain.com</a></p>
          <p class="small">Or message on Instagram: <a href="https://instagram.com/yadav._.mr.raj" target="_blank">@yadav._.mr.raj</a></p>
        </div>
        <div class="card">
          <h3>Quick links</h3>
          <div class="links">
            <a href="https://instagram.com/yadav._.mr.raj" target="_blank">Instagram</a>
            <a href="#">YouTube</a>
            <a href="#">LinkedIn</a>
          </div>
        </div>
      </section>
    </main>

    <footer>
      <div class="small">© <span id="year"></span> Raj Yadav — Built with ❤️</div>
    </footer>
  </div>

  <script>
    // Small helper: fill year
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
