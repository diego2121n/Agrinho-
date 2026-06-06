<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AGRINHO 2050 — Agro Forte e Sustentável</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,700;1,9..144,400&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --verde-escuro: #1a3d1f;
    --verde-campo:  #2d6a2e;
    --verde-folha:  #4a9e4b;
    --verde-neon:   #7fff4f;
    --ouro:         #f5c842;
    --branco:       #f8f5ee;
    --escuro:       #0d1f0e;
  }

  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body {
    background: var(--escuro);
    color: var(--branco);
    font-family: 'Fraunces', serif;
    overflow-x: hidden;
    -webkit-font-smoothing: antialiased;
  }

  /* ── NOISE ── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none; z-index: 9999; opacity: 0.35;
  }

  /* ── HERO ── */
  #hero {
    min-height: 100vh;
    display: grid;
    grid-template-rows: auto 1fr auto;
    position: relative;
    overflow: hidden;
    background: radial-gradient(ellipse 120% 80% at 50% 110%, #2d6a2e 0%, #0d1f0e 55%);
  }
  .hero-grid-lines {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(127,255,79,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(127,255,79,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    animation: gridMove 20s linear infinite;
  }
  @keyframes gridMove {
    from { transform: translateY(0); }
    to   { transform: translateY(60px); }
  }
  .shape { position: absolute; border-radius: 50%; pointer-events: none; opacity: 0.06; }
  .shape-1 { width:600px;height:600px; background:var(--verde-folha); top:-200px;right:-150px; animation:float1 15s ease-in-out infinite; }
  .shape-2 { width:300px;height:300px; background:var(--ouro); bottom:50px;left:-80px; animation:float2 12s ease-in-out infinite; }
  @keyframes float1 { 0%,100%{transform:translate(0,0) rotate(0deg)} 50%{transform:translate(30px,40px) rotate(20deg)} }
  @keyframes float2 { 0%,100%{transform:translate(0,0)} 50%{transform:translate(-20px,30px)} }

  /* ── NAV ── */
  nav {
    position: relative; z-index: 10;
    display: flex; justify-content: space-between; align-items: center;
    padding: 2rem 3rem;
    border-bottom: 1px solid rgba(127,255,79,0.15);
  }
  .nav-logo { font-family:'Bebas Neue',sans-serif; font-size:1.8rem; letter-spacing:.1em; color:var(--verde-neon); }
  .nav-links { display:flex; gap:2.5rem; list-style:none; }
  .nav-links a { font-family:'Space Mono',monospace; font-size:.75rem; color:rgba(248,245,238,.6); text-decoration:none; letter-spacing:.1em; text-transform:uppercase; transition:color .3s; }
  .nav-links a:hover { color:var(--verde-neon); }

  /* ── HERO CONTENT ── */
  .hero-content {
    position:relative; z-index:10;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center; padding:4rem 2rem;
  }
  .hero-eyebrow { font-family:'Space Mono',monospace; font-size:.7rem; letter-spacing:.3em; color:var(--verde-neon); text-transform:uppercase; margin-bottom:1.5rem; opacity:0; animation:fadeUp .8s .3s forwards; }
  .hero-title   { font-family:'Bebas Neue',sans-serif; font-size:clamp(5rem,14vw,13rem); line-height:.9; color:var(--branco); opacity:0; animation:fadeUp .8s .5s forwards; }
  .hero-title span { color:var(--verde-neon); display:block; }
  .hero-subtitle { font-family:'Fraunces',serif; font-size:clamp(1rem,2.5vw,1.4rem); font-weight:300; font-style:italic; color:rgba(248,245,238,.75); max-width:600px; margin:2rem auto 0; line-height:1.6; opacity:0; animation:fadeUp .8s .7s forwards; }
  .hero-cta  { margin-top:3rem; opacity:0; animation:fadeUp .8s .9s forwards; }
  .hero-scroll { position:relative; z-index:10; display:flex; justify-content:center; padding-bottom:2.5rem; opacity:0; animation:fadeIn 1s 1.5s forwards; }
  .scroll-line { width:1px;height:60px; background:linear-gradient(to bottom,var(--verde-neon),transparent); animation:scrollPulse 2s ease-in-out infinite; }
  @keyframes scrollPulse { 0%,100%{opacity:.4;transform:scaleY(1)} 50%{opacity:1;transform:scaleY(1.15)} }
  @keyframes fadeUp { from{opacity:0;transform:translateY(30px)} to{opacity:1;transform:translateY(0)} }
  @keyframes fadeIn { from{opacity:0} to{opacity:1} }

  .btn-primary {
    display:inline-block; background:var(--verde-neon); color:var(--escuro);
    font-family:'Space Mono',monospace; font-size:.8rem; font-weight:700;
    letter-spacing:.15em; text-transform:uppercase; text-decoration:none;
    padding:1rem 2.5rem;
    clip-path:polygon(8px 0%,100% 0%,calc(100% - 8px) 100%,0% 100%);
    transition:background .3s,transform .2s;
  }
  .btn-primary:hover { background:var(--ouro); transform:translateY(-2px); }

  /* ── SECTIONS ── */
  .section-wrap { padding:7rem 3rem; max-width:1200px; margin:0 auto; }
  .section-label {
    font-family:'Space Mono',monospace; font-size:.65rem; letter-spacing:.35em;
    text-transform:uppercase; color:var(--verde-neon); margin-bottom:1.2rem;
    display:flex; align-items:center; gap:1rem;
  }
  .section-label::before { content:''; display:inline-block; width:32px; height:1px; background:var(--verde-neon); }
  .section-title { font-family:'Bebas Neue',sans-serif; font-size:clamp(2.8rem,6vw,5rem); line-height:1; margin-bottom:1.5rem; color:var(--branco); }

  /* ── INTRO ── */
  #intro { display:grid; grid-template-columns:1fr 1fr; gap:6rem; align-items:center; }
  .intro-text p { font-size:1.15rem; line-height:1.8; color:rgba(248,245,238,.75); margin-bottom:1.2rem; }
  .intro-text p strong { color:var(--verde-neon); font-weight:700; }

  .stats-grid { display:grid; grid-template-columns:1fr 1fr; gap:1.5rem; }
  .stat-card {
    background:rgba(45,106,46,.12); border:1px solid rgba(127,255,79,.15);
    padding:2rem 1.5rem; position:relative; overflow:hidden;
    transition:border-color .3s,background .3s;
  }
  .stat-card::after { content:''; position:absolute; bottom:0;left:0; width:100%;height:2px; background:linear-gradient(90deg,var(--verde-neon),transparent); }
  .stat-card:hover { background:rgba(45,106,46,.22); border-color:rgba(127,255,79,.4); }
  .stat-number { font-family:'Bebas Neue',sans-serif; font-size:3.5rem; color:var(--verde-neon); line-height:1; }
  .stat-unit   { font-family:'Bebas Neue',sans-serif; font-size:1.4rem; color:var(--ouro); }
  .stat-desc   { font-family:'Space Mono',monospace; font-size:.65rem; color:rgba(248,245,238,.5); margin-top:.5rem; letter-spacing:.05em; text-transform:uppercase; }

  /* ── DIVIDER ── */
  .divider { width:100%;height:1px; background:linear-gradient(90deg,transparent,rgba(127,255,79,.2),transparent); }

  /* ── TIMELINE (CORRIGIDA) ── */
  #timeline-section {
    background:linear-gradient(180deg,transparent,rgba(45,106,46,.08),transparent);
    padding:7rem 3rem;
  }
  #timeline-section .inner { max-width:1100px; margin:0 auto; }
  .timeline-header { text-align:center; margin-bottom:5rem; }

  .timeline-track {
    position:relative;
    display:flex; flex-direction:column;
  }
  .timeline-track::before {
    content:''; position:absolute;
    left:50%; top:0; bottom:0; width:2px;
    background:linear-gradient(to bottom,transparent,var(--verde-folha) 20%,var(--verde-neon) 50%,var(--ouro) 80%,transparent);
    transform:translateX(-50%);
  }

  .tl-item {
    display:grid;
    grid-template-columns: minmax(0,1fr) 48px minmax(0,1fr);
    align-items:start;
    margin-bottom:4rem;
  }

  .tl-left {
    grid-column:1;
    text-align:right;
    padding:0 2rem 0 0;
    min-width:0;
    word-wrap:break-word;
    overflow-wrap:break-word;
  }
  .tl-dot-col {
    grid-column:2;
    display:flex; justify-content:center; padding-top:4px;
  }
  .tl-right {
    grid-column:3;
    text-align:left;
    padding:0 0 0 2rem;
    min-width:0;
    word-wrap:break-word;
    overflow-wrap:break-word;
  }

  /* Itens pares: conteúdo vai para a direita */
  .tl-item:nth-child(even) .tl-left  { grid-column:3; text-align:left;  padding:0 0 0 2rem; }
  .tl-item:nth-child(even) .tl-dot-col { grid-column:2; }
  .tl-item:nth-child(even) .tl-right { grid-column:1; text-align:right; padding:0 2rem 0 0; display:block; }

  /* Esconde coluna vazia dos itens ímpares */
  .tl-item:nth-child(odd) .tl-right { visibility:hidden; }

  .tl-dot-inner {
    width:16px; height:16px; border-radius:50%;
    background:var(--verde-neon); border:3px solid var(--escuro);
    box-shadow:0 0 0 2px var(--verde-neon),0 0 16px var(--verde-neon);
    position:relative; z-index:2;
    transition:transform .3s;
    flex-shrink:0;
  }
  .tl-item:hover .tl-dot-inner { transform:scale(1.7); background:var(--ouro); box-shadow:0 0 0 2px var(--ouro),0 0 22px var(--ouro); }

  .tl-year  { font-family:'Bebas Neue',sans-serif; font-size:1rem; color:var(--ouro); letter-spacing:.1em; }
  .tl-title { font-family:'Bebas Neue',sans-serif; font-size:1.6rem; color:var(--branco); margin:.2rem 0 .5rem; line-height:1.1; }
  .tl-desc  { font-size:.9rem; line-height:1.75; color:rgba(248,245,238,.65); }

  /* ── PILARES ── */
  .pilares-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:1.5rem; margin-top:3rem; }
  .pilar-card {
    background:rgba(13,31,14,.8); border:1px solid rgba(127,255,79,.1);
    padding:2.5rem 2rem; position:relative; overflow:hidden;
    transition:transform .35s,border-color .35s;
  }
  .pilar-card::before { content:''; position:absolute; top:0;left:0; width:100%;height:3px; background:linear-gradient(90deg,var(--verde-neon),var(--ouro)); transform:scaleX(0); transform-origin:left; transition:transform .4s; }
  .pilar-card:hover::before { transform:scaleX(1); }
  .pilar-card:hover { transform:translateY(-6px); border-color:rgba(127,255,79,.3); }
  .pilar-icon  { font-size:2.8rem; margin-bottom:1.2rem; display:block; }
  .pilar-title { font-family:'Bebas Neue',sans-serif; font-size:1.6rem; color:var(--verde-neon); margin-bottom:.8rem; }
  .pilar-text  { font-size:.9rem; line-height:1.75; color:rgba(248,245,238,.65); }
  .pilar-num   { position:absolute; bottom:1rem;right:1.5rem; font-family:'Bebas Neue',sans-serif; font-size:4rem; color:rgba(127,255,79,.06); line-height:1; }

  /* ── TECNOLOGIAS ── */
  #tecnologias { background:rgba(45,106,46,.06); padding:7rem 3rem; }
  #tecnologias .inner { max-width:1200px; margin:0 auto; }
  .tech-grid { display:grid; grid-template-columns:repeat(4,1fr); gap:1rem; margin-top:3rem; }
  .tech-item { border:1px solid rgba(127,255,79,.12); padding:2rem 1.5rem; text-align:center; transition:background .3s,border-color .3s; }
  .tech-item:hover { background:rgba(127,255,79,.07); border-color:rgba(127,255,79,.35); }
  .tech-emoji { font-size:2.2rem; display:block; margin-bottom:1rem; }
  .tech-name  { font-family:'Space Mono',monospace; font-size:.7rem; letter-spacing:.08em; text-transform:uppercase; color:var(--branco); margin-bottom:.5rem; }
  .tech-desc  { font-size:.8rem; color:rgba(248,245,238,.5); line-height:1.5; }

  /* ── QUOTE ── */
  #quote-section { text-align:center; padding:6rem 3rem; max-width:900px; margin:0 auto; }
  blockquote { font-family:'Fraunces',serif; font-size:clamp(1.6rem,3.5vw,2.4rem); font-style:italic; font-weight:300; line-height:1.5; color:var(--branco); position:relative; padding:0 2rem; }
  blockquote::before { content:'\201C'; font-family:'Bebas Neue',sans-serif; font-size:8rem; color:rgba(127,255,79,.2); position:absolute; top:-2rem;left:-1rem; line-height:1; }
  blockquote em { color:var(--verde-neon); font-style:normal; }
  cite { display:block; font-family:'Space Mono',monospace; font-style:normal; font-size:.7rem; letter-spacing:.2em; color:rgba(248,245,238,.4); text-transform:uppercase; margin-top:2rem; }

  /* ── CTA FINAL ── */
  #cta-final { background:linear-gradient(135deg,var(--verde-campo),var(--verde-escuro)); text-align:center; padding:8rem 3rem; position:relative; overflow:hidden; }
  #cta-final::before { content:'2050'; font-family:'Bebas Neue',sans-serif; font-size:30vw; color:rgba(127,255,79,.04); position:absolute; top:50%;left:50%; transform:translate(-50%,-50%); pointer-events:none; white-space:nowrap; }
  #cta-final .inner { position:relative; z-index:2; }
  #cta-final .section-title { font-size:clamp(3rem,8vw,7rem); }
  #cta-final p { font-size:1.1rem; color:rgba(248,245,238,.75); max-width:560px; margin:1.5rem auto 3rem; line-height:1.7; }

  /* ── FOOTER ── */
  footer { background:var(--escuro); border-top:1px solid rgba(127,255,79,.1); padding:3rem; display:flex; justify-content:space-between; align-items:center; }
  .footer-logo { font-family:'Bebas Neue',sans-serif; font-size:1.4rem; color:var(--verde-neon); letter-spacing:.1em; }
  .footer-text { font-family:'Space Mono',monospace; font-size:.65rem; color:rgba(248,245,238,.35); letter-spacing:.08em; text-align:right; }

  /* ── SCROLL REVEAL ── */
  .reveal { opacity:0; transform:translateY(40px); transition:opacity .8s ease,transform .8s ease; }
  .reveal.visible { opacity:1; transform:translateY(0); }

  /* ── RESPONSIVO ── */
  @media (max-width:900px) {
    nav { padding:1.5rem; }
    .nav-links { display:none; }
    #intro { grid-template-columns:1fr; gap:3rem; }
    .pilares-grid { grid-template-columns:1fr; }
    .tech-grid { grid-template-columns:repeat(2,1fr); }

    .timeline-track::before { left:20px; transform:none; }
    .tl-item {
      grid-template-columns: 48px 1fr !important;
    }
    .tl-item .tl-dot-col  { grid-column:1 !important; grid-row:1; }
    .tl-item .tl-left,
    .tl-item:nth-child(even) .tl-left,
    .tl-item:nth-child(odd)  .tl-left {
      grid-column:2 !important; grid-row:1;
      text-align:left !important;
      padding:0 0 0 1rem !important;
      visibility:visible !important;
    }
    .tl-item .tl-right,
    .tl-item:nth-child(even) .tl-right,
    .tl-item:nth-child(odd)  .tl-right { display:none !important; }

    footer { flex-direction:column; gap:1.5rem; text-align:center; }
    .footer-text { text-align:center; }
    .section-wrap, #timeline-section, #tecnologias { padding:5rem 1.5rem; }
  }
</style>
</head>
<body>

<!-- ═══════════════════════════════════════
     HERO
════════════════════════════════════════ -->
<header id="hero">
  <div class="hero-grid-lines"></div>
  <div class="shape shape-1"></div>
  <div class="shape shape-2"></div>

  <nav>
    <div class="nav-logo">AGRINHO</div>
    <ul class="nav-links">
      <li><a href="#intro">O Desafio</a></li>
      <li><a href="#timeline-section">Jornada</a></li>
      <li><a href="#pilares">Pilares</a></li>
      <li><a href="#tecnologias">Tecnologias</a></li>
    </ul>
  </nav>

  <div class="hero-content">
    <p class="hero-eyebrow">Programa Agrinho — Competição 2025</p>
    <h1 class="hero-title">
      Visão<br>
      <span>2050</span>
    </h1>
    <p class="hero-subtitle">
      Como será o agro forte e sustentável no Brasil —<br>
      onde tecnologia, natureza e comunidade constroem juntos o futuro do campo.
    </p>
    <div class="hero-cta">
      <a href="#intro" class="btn-primary">Explorar o Futuro</a>
    </div>
  </div>

  <div class="hero-scroll"><div class="scroll-line"></div></div>
</header>

<div class="divider"></div>

<!-- ═══════════════════════════════════════
     INTRO / ESTATÍSTICAS
════════════════════════════════════════ -->
<div id="intro" class="section-wrap">
  <div class="intro-text reveal">
    <p class="section-label">O desafio</p>
    <h2 class="section-title">O Brasil que alimenta o mundo</h2>
    <p>O Brasil é uma das maiores potências agrícolas do planeta. Mas o futuro exige mais do que produção — exige <strong>inteligência, respeito e inovação</strong>.</p>
    <p>Em 2050, a população mundial chegará a <strong>10 bilhões de pessoas</strong>. Alimentar todas elas sem destruir o meio ambiente é o maior desafio da nossa geração.</p>
    <p>O agro brasileiro tem a resposta — e começa <strong>aqui, agora, com você</strong>.</p>
  </div>

  <div class="stats-grid reveal">
    <div class="stat-card">
      <div class="stat-number">26<span class="stat-unit">%</span></div>
      <div class="stat-desc">do PIB brasileiro vem do agronegócio</div>
    </div>
    <div class="stat-card">
      <div class="stat-number">10<span class="stat-unit">bi</span></div>
      <div class="stat-desc">pessoas a alimentar em 2050</div>
    </div>
    <div class="stat-card">
      <div class="stat-number">66<span class="stat-unit">%</span></div>
      <div class="stat-desc">aumento da demanda alimentar global</div>
    </div>
    <div class="stat-card">
      <div class="stat-number">214<span class="stat-unit">mi</span></div>
      <div class="stat-desc">hectares cultiváveis no Brasil</div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ═══════════════════════════════════════
     TIMELINE
════════════════════════════════════════ -->
<div id="timeline-section">
  <div class="inner">
    <div class="timeline-header reveal">
      <p class="section-label" style="justify-content:center">A Jornada</p>
      <h2 class="section-title">Do presente ao futuro</h2>
    </div>

    <div class="timeline-track">

      <!-- 2025 — ímpar: conteúdo à esquerda -->
      <div class="tl-item reveal">
        <div class="tl-left">
          <div class="tl-year">2025</div>
          <div class="tl-title">Ponto de Partida</div>
          <div class="tl-desc">O Brasil consolida sua posição como celeiro do mundo e começa a digitalizar suas fazendas. Drones, sensores e dados já fazem parte do dia a dia do produtor rural.</div>
        </div>
        <div class="tl-dot-col"><div class="tl-dot-inner"></div></div>
        <div class="tl-right"></div>
      </div>

      <!-- 2030 — par: conteúdo à direita -->
      <div class="tl-item reveal">
        <div class="tl-right">
          <div class="tl-year">2030</div>
          <div class="tl-title">Agricultura de Precisão</div>
          <div class="tl-desc">Satélites mapeiam cada palmo de solo. A Inteligência Artificial indica quando plantar, irrigar e colher. O desperdício cai 40% e a produtividade dispara.</div>
        </div>
        <div class="tl-dot-col"><div class="tl-dot-inner"></div></div>
        <div class="tl-left"></div>
      </div>

      <!-- 2035 — ímpar: conteúdo à esquerda -->
      <div class="tl-item reveal">
        <div class="tl-left">
          <div class="tl-year">2035</div>
          <div class="tl-title">Carbono Zero no Campo</div>
          <div class="tl-desc">Fazendas brasileiras emitem menos carbono do que absorvem. A integração lavoura-pecuária-floresta (ILPF) torna-se padrão nacional. O Brasil lidera a transição verde global.</div>
        </div>
        <div class="tl-dot-col"><div class="tl-dot-inner"></div></div>
        <div class="tl-right"></div>
      </div>

      <!-- 2040 — par: conteúdo à direita -->
      <div class="tl-item reveal">
        <div class="tl-right">
          <div class="tl-year">2040</div>
          <div class="tl-title">Bioinsumos e Bioeconomia</div>
          <div class="tl-desc">Micro-organismos substituem agrotóxicos químicos. A biodiversidade da Amazônia e do Cerrado é transformada em solução para pragas e doenças, sem destruir o ecossistema.</div>
        </div>
        <div class="tl-dot-col"><div class="tl-dot-inner"></div></div>
        <div class="tl-left"></div>
      </div>

      <!-- 2050 — ímpar: conteúdo à esquerda -->
      <div class="tl-item reveal">
        <div class="tl-left">
          <div class="tl-year">2050</div>
          <div class="tl-title" style="color:var(--verde-neon)">Agro Forte e Sustentável</div>
          <div class="tl-desc">O Brasil alimenta 1/3 da humanidade com o menor impacto ambiental da história. O agricultor é um cientista, um guardião da natureza e um protagonista do futuro.</div>
        </div>
        <div class="tl-dot-col">
          <div class="tl-dot-inner" style="background:var(--ouro);box-shadow:0 0 0 2px var(--ouro),0 0 25px var(--ouro)"></div>
        </div>
        <div class="tl-right"></div>
      </div>

    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ═══════════════════════════════════════
     PILARES
════════════════════════════════════════ -->
<div id="pilares" class="section-wrap">
  <div class="reveal" style="text-align:center">
    <p class="section-label" style="justify-content:center">Os fundamentos</p>
    <h2 class="section-title">Os 6 pilares do Agro 2050</h2>
  </div>

  <div class="pilares-grid">
    <div class="pilar-card reveal">
      <span class="pilar-icon">🌿</span>
      <div class="pilar-title">Sustentabilidade</div>
      <p class="pilar-text">Produzir mais com menos recursos naturais. Usar a ciência para proteger solos, rios e florestas enquanto aumentamos a produção de alimentos.</p>
      <div class="pilar-num">01</div>
    </div>
    <div class="pilar-card reveal">
      <span class="pilar-icon">🤖</span>
      <div class="pilar-title">Inovação Tecnológica</div>
      <p class="pilar-text">IA, robótica, biotecnologia e big data transformam a fazenda num ecossistema inteligente, onde cada decisão é baseada em dados precisos.</p>
      <div class="pilar-num">02</div>
    </div>
    <div class="pilar-card reveal">
      <span class="pilar-icon">💧</span>
      <div class="pilar-title">Gestão da Água</div>
      <p class="pilar-text">Irrigação inteligente que usa até 70% menos água. Sensores no solo evitam desperdícios e garantem que cada gota chegue exatamente onde precisa.</p>
      <div class="pilar-num">03</div>
    </div>
    <div class="pilar-card reveal">
      <span class="pilar-icon">🌍</span>
      <div class="pilar-title">Inclusão Social</div>
      <p class="pilar-text">O futuro do agro inclui agricultores familiares, povos indígenas e comunidades quilombolas. Tecnologia que chega a todos, não apenas às grandes fazendas.</p>
      <div class="pilar-num">04</div>
    </div>
    <div class="pilar-card reveal">
      <span class="pilar-icon">🔬</span>
      <div class="pilar-title">Ciência e Pesquisa</div>
      <p class="pilar-text">Investimento contínuo em pesquisa agropecuária. Novas variedades resistentes ao clima, bioinsumos e soluções biotecnológicas saem dos laboratórios para o campo.</p>
      <div class="pilar-num">05</div>
    </div>
    <div class="pilar-card reveal">
      <span class="pilar-icon">📚</span>
      <div class="pilar-title">Educação Rural</div>
      <p class="pilar-text">Jovens do campo formados como agrônomos digitais, aprendendo desde cedo a combinar o saber tradicional com as ferramentas do século XXI.</p>
      <div class="pilar-num">06</div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ═══════════════════════════════════════
     TECNOLOGIAS
════════════════════════════════════════ -->
<div id="tecnologias">
  <div class="inner" style="max-width:1200px;margin:0 auto;padding:7rem 3rem">
    <div class="reveal" style="text-align:center">
      <p class="section-label" style="justify-content:center">Ferramentas do futuro</p>
      <h2 class="section-title">Tecnologias que vão revolucionar o campo</h2>
    </div>
    <div class="tech-grid">
      <div class="tech-item reveal">
        <span class="tech-emoji">🛰️</span>
        <div class="tech-name">Monitoramento Orbital</div>
        <div class="tech-desc">Satélites analisam lavouras em tempo real, detectando estresse hídrico, pragas e doenças antes que sejam visíveis a olho nu.</div>
      </div>
      <div class="tech-item reveal">
        <span class="tech-emoji">🚁</span>
        <div class="tech-name">Drones Agrícolas</div>
        <div class="tech-desc">Pulverização de precisão, mapeamento de solo e plantio automatizado. Chegam onde tratores não conseguem, com mínimo impacto ambiental.</div>
      </div>
      <div class="tech-item reveal">
        <span class="tech-emoji">🧬</span>
        <div class="tech-name">Edição Genômica</div>
        <div class="tech-desc">Plantas resistentes à seca, calor e doenças, desenvolvidas por CRISPR. Precisão cirúrgica, sem transgênicos controversos.</div>
      </div>
      <div class="tech-item reveal">
        <span class="tech-emoji">🌱</span>
        <div class="tech-name">Bioinsumos</div>
        <div class="tech-desc">Fungos, bactérias e vírus benéficos substituem agrotóxicos químicos. A natureza combatendo a natureza de forma equilibrada e segura.</div>
      </div>
      <div class="tech-item reveal">
        <span class="tech-emoji">⚡</span>
        <div class="tech-name">Energia Solar Rural</div>
        <div class="tech-desc">Fazendas que geram sua própria energia renovável. Painéis entre as lavouras economizam espaço e reduzem custos de produção.</div>
      </div>
      <div class="tech-item reveal">
        <span class="tech-emoji">🤖</span>
        <div class="tech-name">Robótica de Campo</div>
        <div class="tech-desc">Robôs autônomos que plantam, colhem e monitoram 24 horas por dia, com precisão milimétrica e zero desperdício.</div>
      </div>
      <div class="tech-item reveal">
        <span class="tech-emoji">💻</span>
        <div class="tech-name">Inteligência Artificial</div>
        <div class="tech-desc">Algoritmos que preveem safras, otimizam rotas de colheita e recomendam insumos. O agricultor toma a decisão certa sempre.</div>
      </div>
      <div class="tech-item reveal">
        <span class="tech-emoji">🌊</span>
        <div class="tech-name">Irrigação Inteligente</div>
        <div class="tech-desc">Sensores no solo conectados à nuvem liberam água apenas quando e onde necessário. Redução de 70% no consumo hídrico agrícola.</div>
      </div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ═══════════════════════════════════════
     QUOTE
════════════════════════════════════════ -->
<div id="quote-section">
  <blockquote class="reveal">
    "O campo do futuro não é apenas fértil — ele é <em>inteligente</em>, <em>justo</em> e <em>eterno</em>. E o Brasil tem a missão de mostrar ao mundo que isso é possível."
  </blockquote>
  <cite>— Visão AGRINHO 2050</cite>
</div>

<div class="divider"></div>

<!-- ═══════════════════════════════════════
     CTA FINAL
════════════════════════════════════════ -->
<div id="cta-final">
  <div class="inner reveal">
    <p class="section-label" style="justify-content:center">Você faz parte disso</p>
    <h2 class="section-title">O futuro<br>começa hoje</h2>
    <p>Cada jovem que aprende sobre sustentabilidade, que conhece o campo, que imagina soluções — é uma semente do Brasil que queremos em 2050.</p>
    <a href="#hero" class="btn-primary">Voltar ao Início ↑</a>
  </div>
</div>

<!-- ═══════════════════════════════════════
     FOOTER
════════════════════════════════════════ -->
<footer>
  <div class="footer-logo">AGRINHO 2050</div>
  <div class="footer-text">
    Programa Agrinho · Competição 2025<br>
    Tema: Visão 2050 — Agro Forte e Sustentável no Brasil
  </div>
</footer>

<!-- ═══════════════════════════════════════
     JAVASCRIPT
════════════════════════════════════════ -->
<script>
  // Scroll reveal
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

  // Stagger nos grids (efeito cascata)
  document.querySelectorAll('.pilares-grid, .tech-grid, .stats-grid').forEach(grid => {
    grid.querySelectorAll('.reveal').forEach((child, i) => {
      child.style.transitionDelay = `${i * 80}ms`;
    });
  });
</script>

</body>
</html>
