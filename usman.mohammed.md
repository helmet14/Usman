<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Your Name — Portfolio</title>
  <style>
    :root{--accent:#0b7285;--bg:#0f1720;--card:#0b1220;--muted:#9aa4b2}
    *{box-sizing:border-box}body{margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial;background:linear-gradient(180deg,#06080a 0%,#0f1720 100%);color:#e6eef6;line-height:1.5}
    .wrap{max-width:980px;margin:48px auto;padding:24px}
    header{display:flex;gap:16px;align-items:center}
    .avatar{width:88px;height:88px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#4cc9f0);display:flex;align-items:center;justify-content:center;font-weight:700;color:#042b33;font-size:28px}
    h1{margin:0 0 6px;font-size:22px}
    p.lead{margin:0;color:var(--muted)}
    .grid{display:grid;grid-template-columns:1fr 320px;gap:18px;margin-top:22px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,0.6)}
    .skills{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}
    .chip{background:rgba(255,255,255,0.03);padding:6px 10px;border-radius:999px;font-size:13px;color:var(--muted)}
    .projects{display:flex;flex-direction:column;gap:12px}
    .proj{padding:12px;border-radius:8px;background:rgba(0,0,0,0.25);display:flex;justify-content:space-between;align-items:center}
    .proj .meta{max-width:70%}
    .btn{background:var(--accent);color:#042b33;padding:8px 12px;border-radius:8px;border:none;cursor:pointer;font-weight:600}
    footer{margin-top:28px;color:var(--muted);font-size:13px;text-align:center}
    @media(max-width:880px){.grid{grid-template-columns:1fr;}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="avatar" id="avatar">YM</div>
      <div>
        <h1 id="name">Your Name</h1>
        <p class="lead" id="title">Applied Chemistry graduate • Lab work • Quality control</p>
      </div>
    </header>

    <div class="grid">
      <div class="card">
        <h3>About</h3>
        <p id="about">Fresh Applied Chemistry graduate with hands-on internship experience in laboratory techniques, HPGe detector operation, and quality control testing. Strong attention to detail and accurate record-keeping.</p>

        <h3 style="margin-top:16px">Skills</h3>
        <div class="skills" id="skills">
          <span class="chip">Analytical Chemistry</span>
          <span class="chip">Instrumental Analysis</span>
          <span class="chip">Lab Techniques</span>
          <span class="chip">QC Testing</span>
          <span class="chip">Data Analysis</span>
        </div>

        <h3 style="margin-top:16px">Contact</h3>
        <p style="margin:6px 0 0" id="contact">Email: youremail@example.com</p>
        <div style="margin-top:10px">
          <button class="btn" id="downloadBtn">Download CV (PDF)</button>
        </div>
      </div>

      <aside class="card">
        <h3>Projects & Samples</h3>
        <div class="projects" id="projects">
          <div class="proj">
            <div class="meta">
              <strong>Moringa-based ZnO NPs</strong>
              <div style="color:var(--muted);font-size:13px">Green synthesis + antimicrobial tests</div>
            </div>
            <a class="btn" href="#" onclick="openProject(event,'#')">View</a>
          </div>

          <div class="proj">
            <div class="meta">
              <strong>HPGe Detector Work</strong>
              <div style="color:var(--muted);font-size:13px">Sample prep & spectrum analysis</div>
            </div>
            <a class="btn" href="#" onclick="openProject(event,'#')">View</a>
          </div>
        </div>
      </aside>
    </div>

    <footer>Built with a simple JavaScript starter — customize and deploy free on GitHub Pages.</footer>
  </div>

  <script>
    // small interactive bits
    document.getElementById('avatar').textContent = (localStorage.getItem('initials')) || 'YM'
    function openProject(e, url){
      e.preventDefault()
      alert('Replace this with a real project link (GitHub, PDF, or hosted demo).')
    }

    // quick "download CV" that creates a simple text PDF (client-side)
    document.getElementById('downloadBtn').addEventListener('click', async ()=>{
      const text = `${document.getElementById('name').textContent}\n${document.getElementById('title').textContent}\n\nAbout:\n${document.getElementById('about').textContent}`
      const blob = new Blob([text], {type:'text/plain'})
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a'); a.href = url; a.download = 'CV.txt'; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url)
    })

    // easy customization via URL params: ?name=Usman&initials=UM
    const params = new URLSearchParams(location.search)
    if(params.get('name')) document.getElementById('name').textContent = params.get('name')
    if(params.get('title')) document.getElementById('title').textContent = params.get('title')
    if(params.get('initials')) document.getElementById('avatar').textContent = params.get('initials')
  </script>
</body>
</html>
