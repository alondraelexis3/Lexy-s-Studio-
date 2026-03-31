# Lexy-s-Studio-
Público 
<!DOCTYPE html>

<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lexy's Studio – Belleza & Extensión de Pestañas · Juncos PR</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Jost:wght@200;300;400;500&display=swap" rel="stylesheet" />
  <style>
    :root {
      --rose: #e991aa;
      --rose-light: #f7c8d6;
      --rose-pale: #fef3f6;
      --rose-soft: #fde8ef;
      --gold: #d4aa70;
      --gold-light: #eddcb8;
      --gold-pale: #fdf9f2;
      --white: #ffffff;
      --cream: #fff8fa;
      --text: #3d2030;
      --text-light: #8a5f6e;
      --text-muted: #c4a0ae;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { font-family: 'Jost', sans-serif; background: var(--cream); color: var(--text); overflow-x: hidden; }

```
/* NAV */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  display: flex; justify-content: space-between; align-items: center;
  padding: 18px 60px;
  background: rgba(255,248,250,0.96);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid rgba(233,145,170,0.18);
}
.nav-logo { font-family: 'Cormorant Garamond', serif; font-size: 1.6rem; font-weight: 300; letter-spacing: 0.08em; color: var(--text); }
.nav-logo span { color: var(--rose); font-style: italic; }
.nav-links { display: flex; gap: 32px; list-style: none; align-items: center; }
.nav-links a { font-size: 0.73rem; font-weight: 400; letter-spacing: 0.18em; text-transform: uppercase; color: var(--text-light); text-decoration: none; transition: color 0.3s; }
.nav-links a:hover { color: var(--rose); }
.nav-cta { padding: 10px 24px !important; background: linear-gradient(135deg, var(--rose), #d4708a) !important; color: white !important; }

/* HERO */
.hero { min-height: 100vh; display: grid; grid-template-columns: 1fr 1fr; overflow: hidden; }
.hero-left { display: flex; flex-direction: column; justify-content: center; padding: 140px 60px 80px 80px; background: var(--cream); }
.hero-tag { font-size: 0.7rem; letter-spacing: 0.28em; text-transform: uppercase; color: var(--rose); margin-bottom: 28px; display: flex; align-items: center; gap: 12px; }
.hero-tag::before { content: ''; display: inline-block; width: 32px; height: 1px; background: var(--rose); }
.hero h1 { font-family: 'Cormorant Garamond', serif; font-size: clamp(3rem, 4.8vw, 5.2rem); font-weight: 300; line-height: 1.08; color: var(--text); margin-bottom: 28px; }
.hero h1 em { font-style: italic; color: var(--rose); }
.hero-sub { font-size: 0.9rem; font-weight: 300; line-height: 1.8; color: var(--text-light); max-width: 380px; margin-bottom: 48px; }
.btn-primary { display: inline-block; padding: 16px 40px; background: linear-gradient(135deg, var(--rose), #d4708a); color: white; font-size: 0.72rem; font-weight: 400; letter-spacing: 0.2em; text-transform: uppercase; text-decoration: none; border: none; cursor: pointer; transition: all 0.4s ease; }
.btn-primary:hover { box-shadow: 0 8px 30px rgba(233,145,170,0.5); transform: translateY(-2px); }
.btn-secondary { display: inline-block; padding: 15px 36px; background: transparent; color: var(--text); font-size: 0.72rem; font-weight: 400; letter-spacing: 0.2em; text-transform: uppercase; text-decoration: none; border: 1px solid rgba(233,145,170,0.4); cursor: pointer; transition: all 0.3s ease; margin-left: 14px; }
.btn-secondary:hover { border-color: var(--rose); color: var(--rose); }

.hero-right { position: relative; overflow: hidden; background: linear-gradient(145deg, #fde8ef 0%, #fdf0f5 45%, #fdf6ee 100%); }
.hero-art { position: absolute; inset: 0; z-index: 2; display: flex; align-items: center; justify-content: center; }
.lash-art { width: 380px; height: 380px; position: relative; }
.lash-circle { position: absolute; border-radius: 50%; }
.lash-circle-1 { width: 320px; height: 320px; top: 30px; left: 30px; background: radial-gradient(circle at 35% 35%, rgba(255,255,255,0.95), rgba(249,180,200,0.25)); border: 1px solid rgba(233,145,170,0.25); }
.lash-circle-2 { width: 200px; height: 200px; top: 90px; left: 90px; background: radial-gradient(circle at 40% 40%, rgba(255,255,255,0.9), rgba(212,170,112,0.15)); border: 1px solid rgba(233,145,170,0.3); }
.eye-svg { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -55%); width: 220px; }
.floating-badge { position: absolute; background: white; border: 1px solid rgba(233,145,170,0.25); padding: 14px 20px; box-shadow: 0 8px 32px rgba(233,145,170,0.12); animation: float 4s ease-in-out infinite; }
.floating-badge-1 { bottom: 80px; left: 20px; }
.floating-badge-2 { top: 100px; right: 20px; animation-delay: 2s; }
.floating-badge .badge-num { font-family: 'Cormorant Garamond', serif; font-size: 1.6rem; font-weight: 600; color: var(--rose); }
.floating-badge .badge-text { font-size: 0.65rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text-muted); }
@keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
.decor-dots { position: absolute; right: 60px; bottom: 80px; display: grid; grid-template-columns: repeat(5, 8px); gap: 8px; z-index: 1; }
.decor-dots span { display: block; width: 4px; height: 4px; border-radius: 50%; background: rgba(233,145,170,0.35); }

/* ABOUT STRIP */
.about-strip { background: linear-gradient(135deg, #fad8e4 0%, #fce8d4 100%); padding: 60px 80px; display: flex; gap: 60px; align-items: center; }
.about-strip-text { font-family: 'Cormorant Garamond', serif; font-size: clamp(1.3rem, 2vw, 1.85rem); font-weight: 300; font-style: italic; line-height: 1.5; flex: 1; color: var(--text); }
.about-strip-text span { color: var(--rose); }
.about-strip-stats { display: flex; gap: 48px; flex-shrink: 0; }
.stat-num { font-family: 'Cormorant Garamond', serif; font-size: 2.5rem; font-weight: 300; color: var(--rose); display: block; }
.stat-label { font-size: 0.7rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--text-light); }

/* SECTION COMMON */
section { padding: 90px 80px; }
.section-tag { font-size: 0.7rem; letter-spacing: 0.28em; text-transform: uppercase; color: var(--rose); margin-bottom: 16px; display: flex; align-items: center; gap: 12px; }
.section-tag::before { content: ''; display: inline-block; width: 24px; height: 1px; background: var(--rose); }
.section-title { font-family: 'Cormorant Garamond', serif; font-size: clamp(2.2rem, 3.5vw, 3.4rem); font-weight: 300; line-height: 1.15; color: var(--text); margin-bottom: 20px; }
.section-title em { font-style: italic; color: var(--rose); }
.section-sub { font-size: 0.88rem; font-weight: 300; line-height: 1.8; color: var(--text-light); max-width: 480px; }

/* SERVICE CARDS */
.services { background: var(--white); }
.services-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 48px; }
.services-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2px; }
.service-card { background: var(--rose-pale); padding: 44px 38px; position: relative; overflow: hidden; transition: all 0.4s ease; }
.service-card::before { content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 3px; background: linear-gradient(90deg, var(--rose), var(--gold)); transform: scaleX(0); transform-origin: left; transition: transform 0.4s ease; }
.service-card:hover::before { transform: scaleX(1); }
.service-card:hover { background: white; box-shadow: 0 16px 50px rgba(233,145,170,0.12); }
.service-name { font-family: 'Cormorant Garamond', serif; font-size: 1.45rem; font-weight: 400; color: var(--text); margin-bottom: 12px; }
.service-desc { font-size: 0.82rem; font-weight: 300; line-height: 1.75; color: var(--text-light); margin-bottom: 24px; }
.service-duration { font-size: 0.68rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--text-muted); margin-bottom: 6px; }
.service-price { font-family: 'Cormorant Garamond', serif; font-size: 2rem; font-weight: 300; color: var(--rose); }
.service-price sup { font-size: 1rem; vertical-align: super; }
.service-card.featured { background: linear-gradient(160deg, #f0a0be 0%, #e07898 100%); }
.service-card.featured .service-name { color: white; }
.service-card.featured .service-desc { color: rgba(255,255,255,0.88); }
.service-card.featured .service-duration { color: rgba(255,255,255,0.65); }
.service-card.featured .service-price { color: white; }
.service-card.featured:hover { box-shadow: 0 16px 50px rgba(233,145,170,0.35); }
.badge-popular { display: inline-block; padding: 4px 14px; background: rgba(255,255,255,0.28); color: white; font-size: 0.62rem; letter-spacing: 0.18em; text-transform: uppercase; margin-bottom: 20px; }

/* CATEGORY DIVIDER */
.cat-divider { padding: 56px 80px 16px; background: var(--white); }
.cat-divider-inner { display: flex; align-items: center; gap: 24px; }
.cat-divider-line { flex: 1; height: 1px; background: rgba(233,145,170,0.2); }
.cat-divider-label { font-family: 'Cormorant Garamond', serif; font-size: 1.1rem; font-style: italic; font-weight: 300; color: var(--rose); letter-spacing: 0.1em; white-space: nowrap; }

/* BEAUTY SERVICES */
.beauty-services { background: var(--white); padding-top: 16px; }
.beauty-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2px; margin-top: 16px; }

/* COURSES */
.courses { background: linear-gradient(160deg, #fde8ef 0%, #fdf6f0 100%); }
.courses-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 48px; }
.courses-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px; }
.course-card { background: white; padding: 44px 40px; border: 1px solid rgba(233,145,170,0.2); transition: all 0.4s ease; position: relative; overflow: hidden; }
.course-card::after { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px; background: linear-gradient(90deg, var(--rose), var(--gold)); transform: scaleX(0); transform-origin: left; transition: transform 0.4s ease; }
.course-card:hover::after { transform: scaleX(1); }
.course-card:hover { box-shadow: 0 16px 50px rgba(233,145,170,0.15); }
.course-icon { font-size: 1.8rem; margin-bottom: 20px; }
.course-name { font-family: 'Cormorant Garamond', serif; font-size: 1.5rem; font-weight: 400; color: var(--text); margin-bottom: 12px; }
.course-desc { font-size: 0.83rem; font-weight: 300; line-height: 1.75; color: var(--text-light); margin-bottom: 24px; }
.course-includes { list-style: none; margin-bottom: 28px; display: flex; flex-direction: column; gap: 8px; }
.course-includes li { font-size: 0.8rem; color: var(--text-light); display: flex; align-items: center; gap: 10px; }
.course-includes li::before { content: '✦'; color: var(--rose); font-size: 0.6rem; flex-shrink: 0; }
.course-price-wrap { display: flex; align-items: baseline; gap: 8px; }
.course-from { font-size: 0.7rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--text-muted); }
.course-price { font-family: 'Cormorant Garamond', serif; font-size: 2.2rem; font-weight: 300; color: var(--rose); }
.course-price sup { font-size: 1rem; vertical-align: super; }
.course-note { font-size: 0.72rem; color: var(--text-muted); font-style: italic; margin-top: 6px; }
.course-card.highlight { background: linear-gradient(160deg, var(--text) 0%, #5a2535 100%); }
.course-card.highlight .course-name { color: white; }
.course-card.highlight .course-desc { color: rgba(255,255,255,0.7); }
.course-card.highlight .course-includes li { color: rgba(255,255,255,0.7); }
.course-card.highlight .course-includes li::before { color: var(--rose-light); }
.course-card.highlight .course-from { color: rgba(255,255,255,0.45); }
.course-card.highlight .course-price { color: var(--gold-light); }
.course-card.highlight .course-note { color: rgba(255,255,255,0.4); }

/* GALLERY */
.gallery { background: var(--rose-pale); }
.gallery-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 44px; }
.gallery-grid { display: grid; grid-template-columns: repeat(12, 1fr); grid-template-rows: repeat(2, 250px); gap: 10px; }
.gallery-item { overflow: hidden; position: relative; }
.gallery-item:nth-child(1) { grid-column: span 5; grid-row: span 2; }
.gallery-item:nth-child(2) { grid-column: span 4; }
.gallery-item:nth-child(3) { grid-column: span 3; }
.gallery-item:nth-child(4) { grid-column: span 3; }
.gallery-item:nth-child(5) { grid-column: span 4; }
.gallery-placeholder { width: 100%; height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 0.68rem; letter-spacing: 0.15em; text-transform: uppercase; transition: transform 0.6s ease; color: rgba(61,32,48,0.45); }
.gallery-item:hover .gallery-placeholder { transform: scale(1.04); }
.gallery-item:nth-child(1) .gallery-placeholder { background: linear-gradient(160deg, #f2b8c8 0%, #e898b0 100%); }
.gallery-item:nth-child(2) .gallery-placeholder { background: linear-gradient(160deg, #f8d0dc 0%, #edb0c0 100%); }
.gallery-item:nth-child(3) .gallery-placeholder { background: linear-gradient(160deg, #f0dcc0 0%, #e0c090 100%); }
.gallery-item:nth-child(4) .gallery-placeholder { background: linear-gradient(160deg, #fae8d0 0%, #ecd0a0 100%); }
.gallery-item:nth-child(5) .gallery-placeholder { background: linear-gradient(160deg, #ecc8d4 0%, #d8a8b8 100%); }
.gallery-overlay { position: absolute; inset: 0; background: rgba(61,32,48,0.28); display: flex; align-items: center; justify-content: center; opacity: 0; transition: opacity 0.4s ease; }
.gallery-item:hover .gallery-overlay { opacity: 1; }
.gallery-overlay-text { font-family: 'Cormorant Garamond', serif; font-size: 1.2rem; font-style: italic; color: white; text-align: center; padding: 0 20px; }
.gallery-note { margin-top: 16px; font-size: 0.75rem; color: var(--text-muted); font-style: italic; text-align: center; }

/* CONTACT */
.contact { background: white; display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: start; }
.contact-detail { margin-top: 40px; display: flex; flex-direction: column; gap: 22px; }
.contact-item { display: flex; gap: 18px; align-items: flex-start; }
.contact-item-icon { width: 40px; height: 40px; border: 1px solid rgba(233,145,170,0.3); display: flex; align-items: center; justify-content: center; flex-shrink: 0; color: var(--rose); }
.contact-item-label { font-size: 0.68rem; letter-spacing: 0.18em; text-transform: uppercase; color: var(--text-muted); margin-bottom: 4px; }
.contact-item-value { font-size: 0.9rem; font-weight: 300; color: var(--text); }
.contact-form { display: flex; flex-direction: column; gap: 18px; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.form-group { display: flex; flex-direction: column; gap: 8px; }
.form-group label { font-size: 0.68rem; letter-spacing: 0.18em; text-transform: uppercase; color: var(--text-muted); }
.form-group input, .form-group select, .form-group textarea { padding: 13px 18px; border: 1px solid rgba(233,145,170,0.25); background: var(--rose-pale); font-family: 'Jost', sans-serif; font-size: 0.88rem; font-weight: 300; color: var(--text); outline: none; transition: border-color 0.3s; resize: none; -webkit-appearance: none; }
.form-group input:focus, .form-group select:focus, .form-group textarea:focus { border-color: var(--rose); background: white; }
.form-group textarea { min-height: 110px; }
.form-submit { width: 100%; padding: 18px; background: linear-gradient(135deg, var(--rose), #d4708a); color: white; border: none; font-family: 'Jost', sans-serif; font-size: 0.72rem; font-weight: 400; letter-spacing: 0.22em; text-transform: uppercase; cursor: pointer; transition: all 0.4s ease; margin-top: 6px; }
.form-submit:hover { box-shadow: 0 8px 30px rgba(233,145,170,0.45); transform: translateY(-2px); }
.form-note { font-size: 0.75rem; color: var(--text-muted); text-align: center; font-style: italic; }

/* SOBRE MÍ */
.sobre-mi { background: var(--white); padding: 90px 80px; }
.sobre-mi-inner { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; }
.sobre-mi-photos { position: relative; height: 540px; }
.sobre-foto { position: absolute; overflow: hidden; box-shadow: 0 20px 60px rgba(61,32,48,0.12); }
.sobre-foto img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.6s ease; }
.sobre-foto:hover img { transform: scale(1.04); }
.sobre-foto-1 { width: 260px; height: 340px; top: 0; left: 0; z-index: 3; border: 6px solid white; }
.sobre-foto-2 { width: 220px; height: 280px; top: 60px; left: 200px; z-index: 2; border: 6px solid white; }
.sobre-foto-3 { width: 200px; height: 260px; top: 260px; left: 80px; z-index: 4; border: 6px solid white; }
.sobre-deco-ring { position: absolute; width: 180px; height: 180px; border-radius: 50%; border: 1px solid rgba(233,145,170,0.3); top: 20px; right: 20px; z-index: 1; }
.sobre-deco-dot { position: absolute; width: 80px; height: 80px; border-radius: 50%; background: linear-gradient(135deg, var(--rose-soft), var(--gold-pale)); bottom: 40px; right: 40px; z-index: 1; }
.sobre-parrafo { font-size: 0.9rem; font-weight: 300; line-height: 1.85; color: var(--text-light); margin-bottom: 18px; }
.sobre-parrafo strong { color: var(--text); font-weight: 500; }
.sobre-valores { display: flex; flex-direction: column; gap: 16px; margin: 28px 0; }
.valor-item { display: flex; gap: 16px; align-items: flex-start; }
.valor-icon { color: var(--rose); font-size: 0.7rem; margin-top: 4px; flex-shrink: 0; }
.valor-title { font-size: 0.85rem; font-weight: 500; color: var(--text); margin-bottom: 2px; }
.valor-desc { font-size: 0.78rem; font-weight: 300; color: var(--text-muted); }
@media (max-width: 900px) {
  .sobre-mi { padding: 60px 24px; }
  .sobre-mi-inner { grid-template-columns: 1fr; gap: 40px; }
  .sobre-mi-photos { height: 320px; }
  .sobre-foto-1 { width: 160px; height: 210px; }
  .sobre-foto-2 { width: 140px; height: 175px; left: 130px; top: 40px; }
  .sobre-foto-3 { width: 130px; height: 165px; top: 155px; left: 50px; }
}

/* FOOTER */
footer { background: var(--text); color: rgba(255,255,255,0.5); padding: 48px 80px; display: flex; justify-content: space-between; align-items: center; }
.footer-logo { font-family: 'Cormorant Garamond', serif; font-size: 1.4rem; font-weight: 300; color: white; }
.footer-logo span { color: var(--rose-light); font-style: italic; }
.footer-copy { font-size: 0.72rem; letter-spacing: 0.08em; }
.footer-socials { display: flex; gap: 16px; }
.footer-socials a { width: 36px; height: 36px; border: 1px solid rgba(255,255,255,0.15); display: flex; align-items: center; justify-content: center; color: rgba(255,255,255,0.5); text-decoration: none; font-size: 0.7rem; transition: all 0.3s; }
.footer-socials a:hover { border-color: var(--rose-light); color: var(--rose-light); }

/* ANIMATIONS */
.fade-up { opacity: 0; transform: translateY(30px); animation: fadeUp 0.8s ease forwards; }
@keyframes fadeUp { to { opacity: 1; transform: translateY(0); } }
.delay-1 { animation-delay: 0.2s; } .delay-2 { animation-delay: 0.4s; } .delay-3 { animation-delay: 0.6s; }

/* RESPONSIVE */
@media (max-width: 900px) {
  nav { padding: 16px 24px; }
  .nav-links { display: none; }
  .hero { grid-template-columns: 1fr; min-height: auto; }
  .hero-left { padding: 120px 24px 60px; }
  .hero-right { height: 360px; }
  section { padding: 60px 24px; }
  .cat-divider { padding: 40px 24px 10px; }
  .about-strip { flex-direction: column; padding: 48px 24px; gap: 32px; }
  .about-strip-stats { gap: 24px; }
  .services-grid, .beauty-grid { grid-template-columns: 1fr; }
  .services-header, .courses-header { flex-direction: column; align-items: flex-start; gap: 20px; }
  .courses-grid { grid-template-columns: 1fr; }
  .gallery-grid { grid-template-columns: 1fr 1fr; grid-template-rows: auto; }
  .gallery-item { grid-column: span 1 !important; grid-row: span 1 !important; height: 180px; }
  .contact { grid-template-columns: 1fr; gap: 40px; }
  .form-row { grid-template-columns: 1fr; }
  footer { flex-direction: column; gap: 20px; text-align: center; padding: 36px 24px; }
}
```

  </style>
</head>
<body>

  <!-- NAV -->

  <nav>
    <div class="nav-logo">Lexy's <span>Studio</span></div>
    <ul class="nav-links">
      <li><a href="#pestanas">Pestañas</a></li>
      <li><a href="#cejas">Cejas & Depilación</a></li>
      <li><a href="#cursos">Cursos</a></li>
      <li><a href="#galeria">Galería</a></li>
      <li><a href="#contacto" class="nav-cta">Reservar Cita</a></li>
    </ul>
  </nav>

  <!-- HERO -->

  <section class="hero" id="inicio">
    <div class="hero-left">
      <div class="hero-tag fade-up">Belleza Premium · Juncos, Puerto Rico</div>
      <h1 class="fade-up delay-1">Tu mirada,<br><em>redefinida</em><br>con arte</h1>
      <p class="hero-sub fade-up delay-2">
        Extensión de pestañas, diseño de cejas, depilación y cursos certificados. Más de 7 años transformando miradas con técnica, pasión y dedicación.
      </p>
      <div class="fade-up delay-3">
        <a href="#contacto" class="btn-primary">Reservar Cita</a>
        <a href="#pestanas" class="btn-secondary">Ver Servicios</a>
      </div>
    </div>

```
<div class="hero-right">
  <div class="decor-dots">
    <span></span><span></span><span></span><span></span><span></span>
    <span></span><span></span><span></span><span></span><span></span>
    <span></span><span></span><span></span><span></span><span></span>
  </div>
  <div class="hero-art">
    <div class="lash-art">
      <div class="lash-circle lash-circle-1"></div>
      <div class="lash-circle lash-circle-2"></div>
      <svg class="eye-svg" viewBox="0 0 220 120" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M10 60 C50 10, 170 10, 210 60 C170 110, 50 110, 10 60Z" fill="white" stroke="#f0b0c0" stroke-width="1.5"/>
        <circle cx="110" cy="60" r="28" fill="url(#irisGrad)"/>
        <circle cx="110" cy="60" r="14" fill="#3d2030"/>
        <circle cx="118" cy="52" r="5" fill="rgba(255,255,255,0.75)"/>
        <g stroke="#3d2030" stroke-width="1.8" stroke-linecap="round">
          <line x1="60" y1="28" x2="52" y2="8"/>
          <line x1="75" y1="18" x2="72" y2="-2"/>
          <line x1="92" y1="12" x2="92" y2="-8"/>
          <line x1="110" y1="10" x2="112" y2="-10"/>
          <line x1="128" y1="12" x2="130" y2="-8"/>
          <line x1="145" y1="18" x2="149" y2="-1"/>
          <line x1="160" y1="28" x2="168" y2="8"/>
        </g>
        <path d="M10 60 C50 10, 170 10, 210 60" stroke="#3d2030" stroke-width="2" fill="none" stroke-linecap="round"/>
        <defs>
          <radialGradient id="irisGrad" cx="40%" cy="40%" r="60%">
            <stop offset="0%" stop-color="#e8a0b8"/>
            <stop offset="100%" stop-color="#9a5068"/>
          </radialGradient>
        </defs>
      </svg>
    </div>
    <div class="floating-badge floating-badge-1">
      <div class="badge-num">7+ años</div>
      <div class="badge-text">de experiencia</div>
    </div>
    <div class="floating-badge floating-badge-2">
      <div class="badge-num">★ 5.0</div>
      <div class="badge-text">Clientes felices</div>
    </div>
  </div>
</div>
```

  </section>

  <!-- ABOUT STRIP -->

  <div class="about-strip">
    <div class="about-strip-text">
      "Pestañas, cejas y belleza que <span>transforman</span> tu mirada — sin necesidad de maquillaje."
    </div>
    <div class="about-strip-stats">
      <div><span class="stat-num">7+</span><span class="stat-label">Años de experiencia</span></div>
      <div><span class="stat-num">500+</span><span class="stat-label">Clientas atendidas</span></div>
      <div><span class="stat-num">10+</span><span class="stat-label">Servicios disponibles</span></div>
    </div>
  </div>

  <!-- EXTENSIÓN DE PESTAÑAS -->

  <section class="services" id="pestanas">
    <div class="services-header">
      <div>
        <div class="section-tag">Extensión de Pestañas</div>
        <h2 class="section-title">Diseñado para<br><em>tu mirada única</em></h2>
      </div>
      <p class="section-sub">Cada técnica adaptada a tu forma de ojo y el look que deseas lograr.</p>
    </div>
    <div class="services-grid">
      <div class="service-card">
        <div class="service-name">Extensión Clásica</div>
        <p class="service-desc">Una extensión por pestaña natural. Ideal para un look elegante y natural que realza sin exagerar.</p>
        <div class="service-duration">Duración: 90 – 120 min</div>
        <div class="service-price"><sup>$</sup>100</div>
      </div>
      <div class="service-card featured">
        <div class="badge-popular">⋆ Más Popular</div>
        <div class="service-name">Volumen Ruso</div>
        <p class="service-desc">Abanicos 2D a 6D por pestaña natural. Máximo volumen y densidad para una mirada dramática y lujosa.</p>
        <div class="service-duration">Duración: 120 – 150 min</div>
        <div class="service-price"><sup>$</sup>140</div>
      </div>
      <div class="service-card">
        <div class="service-name">Híbrido</div>
        <p class="service-desc">Combinación de técnica clásica y volumen. Resultado natural con fullness estratégico. Lo mejor de dos mundos.</p>
        <div class="service-duration">Duración: 110 – 130 min</div>
        <div class="service-price"><sup>$</sup>120</div>
        <p class="service-desc">Abanicos ultra-ligeros de 8D a 16D. Para quienes desean una mirada ultra-densa y espectacular.</p>
        <div class="service-duration">Duración: 150 – 180 min</div>
        <div class="service-price"><sup>$</sup>170</div>
      </div>
      <div class="service-card">
        <div class="service-name">Relleno</div>
        <p class="service-desc">Mantenimiento cada 2-3 semanas para mantener tu look perfecto. Requiere extensiones previas en buen estado.</p>
        <div class="service-duration">Duración: 60 – 90 min</div>
        <div class="service-price"><sup>$</sup>65 <span style="font-size:1rem;color:var(--text-muted);font-family:'Jost',sans-serif;font-weight:300;">en adelante</span></div>
      </div>
      <div class="service-card">
        <div class="service-name">Retiro de Extensiones</div>
        <p class="service-desc">Retiro profesional y cuidadoso con productos especializados. Sin dañar tus pestañas naturales.</p>
        <div class="service-duration">Duración: 30 – 45 min</div>
        <div class="service-price"><sup>$</sup>20</div>
      </div>
    </div>
  </section>

  <!-- CEJAS & DEPILACIÓN -->

  <div class="cat-divider" id="cejas">
    <div class="cat-divider-inner">
      <div class="cat-divider-line"></div>
      <div class="cat-divider-label">✦ Cejas & Depilación ✦</div>
      <div class="cat-divider-line"></div>
    </div>
  </div>

  <section class="beauty-services">
    <div class="services-header">
      <div>
        <div class="section-tag">Diseño & Depilación</div>
        <h2 class="section-title">Cejas que<br><em>enmarcan tu rostro</em></h2>
      </div>
      <p class="section-sub">Realzamos tus rasgos naturales con técnicas de precisión y productos de calidad.</p>
    </div>
    <div class="beauty-grid">
      <div class="service-card">
        <div class="service-name">Depilación de Cejas</div>
        <p class="service-desc">Diseño y depilación de cejas con hilo o cera para definir perfectamente tu arco y dar simetría a tu rostro.</p>
        <div class="service-price" style="font-size:1.4rem;color:var(--text-muted);font-family:'Jost',sans-serif;font-weight:300;">Consultar precio</div>
      </div>
      <div class="service-card featured">
        <div class="badge-popular">⋆ Más Solicitado</div>
        <div class="service-name">Laminado de Cejas</div>
        <p class="service-desc">Técnica que reestructura los vellos para lograr un efecto peinado, voluminoso y perfectamente definido que dura semanas.</p>
        <div class="service-duration">Duración: 60 – 75 min</div>
        <div class="service-price" style="font-size:1.3rem;">Consultar precio</div>
      </div>
      <div class="service-card">
        <div class="service-name">Tinte de Cejas Vegetal</div>
        <p class="service-desc">Tinte 100% vegetal que colorea y define las cejas de forma natural. Rellena zonas claras y da profundidad a tu mirada.</p>
        <div class="service-duration">Duración: 30 – 45 min</div>
        <div class="service-price" style="font-size:1.4rem;color:var(--text-muted);font-family:'Jost',sans-serif;font-weight:300;">Consultar precio</div>
      </div>
      <div class="service-card">
        <div class="service-name">Depilación Facial</div>
        <p class="service-desc">Depilación de bigote, mentón y zonas del rostro con métodos suaves que cuidan tu piel y te dejan impecable.</p>
        <div class="service-price" style="font-size:1.4rem;color:var(--text-muted);font-family:'Jost',sans-serif;font-weight:300;">Consultar precio</div>
      </div>
      <div class="service-card">
        <div class="service-name">Depilación Corporal</div>
        <p class="service-desc">Servicio completo de depilación corporal con cera. Piernas, axilas, brazos y más — piel suave y libre de vellos por semanas.</p>
        <div class="service-price" style="font-size:1.4rem;color:var(--text-muted);font-family:'Jost',sans-serif;font-weight:300;">Consultar precio</div>
      </div>
      <div class="service-card">
        <div class="service-name">Combo Cejas Completo</div>
        <p class="service-desc">Incluye diseño, depilación y tinte vegetal de cejas. El paquete perfecto para unas cejas completamente transformadas.</p>
        <div class="service-price" style="font-size:1.4rem;color:var(--text-muted);font-family:'Jost',sans-serif;font-weight:300;">Consultar precio</div>
      </div>
    </div>
  </section>

  <!-- CURSOS -->

  <section class="courses" id="cursos">
    <div class="courses-header">
      <div>
        <div class="section-tag">Formación Profesional</div>
        <h2 class="section-title">Aprende el arte<br><em>de las pestañas</em></h2>
      </div>
      <p class="section-sub">Cursos personalizados con más de 7 años de experiencia. Atención individualizada para que domines cada técnica.</p>
    </div>
    <div class="courses-grid">
      <div class="course-card">
        <div class="course-icon">🎓</div>
        <div class="course-name">Clásico & Soft Volumen</div>
        <p class="course-desc">Domina las bases de la extensión clásica y da tus primeros pasos en el volumen suave. Perfecto para principiantes o quienes desean perfeccionar su técnica.</p>
        <ul class="course-includes">
          <li>Teoría completa de extensión clásica</li>
          <li>Técnica Soft Volumen paso a paso</li>
          <li>Selección de curvaturas y grosores</li>
          <li>Práctica supervisada en maniquí y modelo</li>
          <li>Certificado al finalizar</li>
        </ul>
        <div class="course-price-wrap">
          <div class="course-price"><sup>$</sup>650</div>
        </div>
        <p class="course-note">* Se separa con $100</p>
      </div>
      <div class="course-card highlight">
        <div class="course-icon">✨</div>
        <div class="course-name">Volumen Ruso & Mega Volumen</div>
        <p class="course-desc">Técnicas avanzadas de abanicos 2D–6D y mega volumen 8D–16D. Para quienes tienen bases y quieren elevar su nivel al máximo profesional.</p>
        <ul class="course-includes">
          <li>Técnica de abanicos Volumen Ruso (2D–6D)</li>
          <li>Mega Volumen (8D–16D)</li>
          <li>Velocidad y precisión en abanicos</li>
          <li>Diseños: Cateye, Dollye, Open Eye</li>
          <li>Práctica intensiva con modelo real</li>
          <li>Certificado al finalizar</li>
        </ul>
        <div class="course-price-wrap">
          <div class="course-price"><sup>$</sup>850</div>
        </div>
        <p class="course-note">* Se separa con $100</p>
      </div>
      <div class="course-card" style="grid-column: span 2; background: linear-gradient(135deg, #fde8ef 0%, #fdf0f5 100%); border: 1px solid rgba(233,145,170,0.3);">
        <div class="course-icon">👑</div>
        <div class="course-name">Las 3 Técnicas — Paquete Completo</div>
        <p class="course-desc">Domina Clásico, Volumen Ruso y Mega Volumen en un solo curso intensivo. El paquete más completo para convertirte en lash artist profesional.</p>
        <ul class="course-includes" style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
          <li>Extensión Clásica completa</li>
          <li>Volumen Ruso 2D–6D</li>
          <li>Mega Volumen 8D–16D</li>
          <li>Diseños avanzados</li>
          <li>Práctica con modelo real</li>
          <li>Certificado al finalizar</li>
        </ul>
        <div class="course-price-wrap" style="align-items:center;gap:16px;">
          <div class="course-price" style="font-size:2.8rem;"><sup>$</sup>1,200</div>
          <div style="font-size:0.8rem;color:var(--text-light);font-style:italic;">Ahorra $300 vs cursos individuales</div>
        </div>
        <p class="course-note">* Se separa con $100</p>
      </div>
    </div>
    <div style="margin-top:32px;text-align:center;">
      <p style="font-size:0.85rem;color:var(--text-light);margin-bottom:20px;font-style:italic;">
        Cursos 100% personalizados · Cupo limitado · Consulta fechas disponibles
      </p>
      <a href="#contacto" class="btn-primary">Solicitar Información de Cursos</a>
    </div>
  </section>

  <!-- GALERÍA -->

  <section class="gallery" id="galeria">
    <div class="gallery-header">
      <div>
        <div class="section-tag">Galería de Trabajos</div>
        <h2 class="section-title">Cada mirada<br><em>cuenta su historia</em></h2>
      </div>
      <p class="section-sub" style="text-align:right;">Resultados reales de nuestros servicios. Cada trabajo hecho con precisión y amor.</p>
    </div>
    <div class="gallery-grid">
      <div class="gallery-item">
        <img src="https://i.ibb.co/kgbBkGcP/5-DCD63-F9-D6-E1-407-A-9-AAC-DB68-B7-A67840.jpg" alt="Extensión Clásica" style="width:100%;height:100%;object-fit:cover;transition:transform 0.6s ease;" onmouseover="this.style.transform='scale(1.04)'" onmouseout="this.style.transform='scale(1)'"/>
        <div class="gallery-overlay"><div class="gallery-overlay-text">Extensión Clásica</div></div>
      </div>
      <div class="gallery-item">
        <img src="https://i.ibb.co/sJq1TPcM/IMG-7133.jpg" alt="Híbrido" style="width:100%;height:100%;object-fit:cover;transition:transform 0.6s ease;" onmouseover="this.style.transform='scale(1.04)'" onmouseout="this.style.transform='scale(1)'"/>
        <div class="gallery-overlay"><div class="gallery-overlay-text">Híbrido</div></div>
      </div>
      <div class="gallery-item">
        <img src="https://i.ibb.co/B5QGGR7t/IMG-3841.jpg" alt="Volumen Ruso" style="width:100%;height:100%;object-fit:cover;transition:transform 0.6s ease;" onmouseover="this.style.transform='scale(1.04)'" onmouseout="this.style.transform='scale(1)'"/>
        <div class="gallery-overlay"><div class="gallery-overlay-text">Volumen Ruso</div></div>
      </div>
      <div class="gallery-item">
        <img src="https://i.ibb.co/C3JZVKyx/DB87-B336-DB11-4050-9860-19-E8-D5-C92534.jpg" alt="Mega Volumen" style="width:100%;height:100%;object-fit:cover;transition:transform 0.6s ease;" onmouseover="this.style.transform='scale(1.04)'" onmouseout="this.style.transform='scale(1)'"/>
        <div class="gallery-overlay"><div class="gallery-overlay-text">Mega Volumen</div></div>
      </div>
      <div class="gallery-item">
        <img src="https://i.ibb.co/q3xvzZSQ/IMG-7138.jpg" alt="Depilación de Cejas" style="width:100%;height:100%;object-fit:cover;transition:transform 0.6s ease;" onmouseover="this.style.transform='scale(1.04)'" onmouseout="this.style.transform='scale(1)'"/>
        <div class="gallery-overlay"><div class="gallery-overlay-text">Depilación de Cejas</div></div>
      </div>
    </div>
    <p class="gallery-note">✦ Agrega aquí tus fotos reales de trabajos realizados ✦</p>
  </section>

  <!-- SOBRE MÍ -->

  <section class="sobre-mi" id="sobre-mi">
    <div class="sobre-mi-inner">
      <div class="sobre-mi-photos">
        <div class="sobre-foto sobre-foto-1">
          <img src="https://i.ibb.co/ycgdPrdm/photo-mar-13-2023-10-04-45-am.jpg" alt="Lexy" />
        </div>
        <div class="sobre-foto sobre-foto-2">
          <img src="https://i.ibb.co/d4VbVTwm/photo-mar-13-2023-10-01-14-am.jpg" alt="Lexy Studio" />
        </div>
        <div class="sobre-foto sobre-foto-3">
          <img src="https://i.ibb.co/LXVC9xDg/photo-mar-13-2023-10-14-02-am.jpg" alt="Lexy trabajando" />
        </div>
        <div class="sobre-deco-ring"></div>
        <div class="sobre-deco-dot"></div>
      </div>
      <div class="sobre-mi-text">
        <div class="section-tag">Sobre Mí</div>
        <h2 class="section-title">La artista<br><em>detrás de tu mirada</em></h2>
        <p class="sobre-parrafo">
          Hola, soy <strong>Lexy</strong> — lash artist y especialista en belleza con más de <strong>7 años</strong> de experiencia transformando miradas en Juncos, Puerto Rico. Mi pasión nació del deseo de hacer que cada clienta se sienta segura, bella y radiante sin esfuerzo.
        </p>
        <p class="sobre-parrafo">
          Me especializo en extensión de pestañas, diseño de cejas y depilación, siempre con técnicas actualizadas y productos de la más alta calidad. Cada servicio es personalizado porque creo que cada mirada cuenta su propia historia.
        </p>
        <div class="sobre-valores">
          <div class="valor-item">
            <div class="valor-icon">✦</div>
            <div>
              <div class="valor-title">Técnica & Precisión</div>
              <div class="valor-desc">Cada pestaña colocada con cuidado y dedicación</div>
            </div>
          </div>
          <div class="valor-item">
            <div class="valor-icon">✦</div>
            <div>
              <div class="valor-title">Productos Premium</div>
              <div class="valor-desc">Solo materiales de alta calidad para tu seguridad</div>
            </div>
          </div>
          <div class="valor-item">
            <div class="valor-icon">✦</div>
            <div>
              <div class="valor-title">Atención Personalizada</div>
              <div class="valor-desc">Tu comodidad y satisfacción son mi prioridad</div>
            </div>
          </div>
        </div>
        <a href="#contacto" class="btn-primary" style="margin-top:8px;display:inline-block;">Agenda tu cita conmigo</a>
      </div>
    </div>
  </section>

  <!-- CONTACTO -->

  <section class="contact" id="contacto">
    <div class="contact-info">
      <div class="section-tag">Reservaciones</div>
      <h2 class="section-title">Agenda tu<br><em>cita ideal</em></h2>
      <p class="section-sub" style="margin-top:16px;">Completa el formulario y te contactaremos para confirmar tu cita. ¡Nos encanta conocer a nuestras clientas!</p>
      <div class="contact-detail">
        <div class="contact-item">
          <div class="contact-item-icon">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 9.81a19.79 19.79 0 01-3.07-8.67A2 2 0 012.18 1h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.91 8.15a16 16 0 006.94 6.94l1.51-1.51a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/></svg>
          </div>
          <div><div class="contact-item-label">Teléfono / WhatsApp</div><div class="contact-item-value">787-368-0329</div></div>
        </div>
        <div class="contact-item">
          <div class="contact-item-icon">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
          </div>
          <div><div class="contact-item-label">Ubicación</div><div class="contact-item-value">Juncos, Puerto Rico</div></div>
        </div>
        <div class="contact-item">
          <div class="contact-item-icon">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
          </div>
          <div><div class="contact-item-label">Horario</div><div class="contact-item-value">Lun – Sáb · 9:00 am – 7:00 pm</div></div>
        </div>
        <div class="contact-item">
          <div class="contact-item-icon">💳</div>
          <div><div class="contact-item-label">Métodos de Pago</div><div class="contact-item-value">Efectivo · ATH Móvil · Klarna</div></div>
        </div>
      </div>
    </div>

```
<div>
  <div class="contact-form">
    <div class="form-row">
      <div class="form-group"><label>Nombre</label><input type="text" placeholder="Tu nombre" /></div>
      <div class="form-group"><label>Teléfono</label><input type="tel" placeholder="Tu número" /></div>
    </div>
    <div class="form-group"><label>Correo Electrónico</label><input type="email" placeholder="tu@correo.com" /></div>
    <div class="form-group">
      <label>Servicio de Interés</label>
      <select>
        <option value="" disabled selected>Selecciona un servicio...</option>
        <optgroup label="── Extensión de Pestañas ──">
          <option>Extensión Clásica – $800</option>
          <option>Volumen Ruso – $1,200</option>
          <option>Híbrido – $1,000</option>
          <option>Mega Volumen – $1,400</option>
          <option>Relleno – $500</option>
          <option>Retiro de Extensiones – $250</option>
        </optgroup>
        <optgroup label="── Cejas & Depilación ──">
          <option>Depilación de Cejas</option>
          <option>Laminado de Cejas</option>
          <option>Tinte de Cejas Vegetal</option>
          <option>Combo Cejas Completo</option>
          <option>Depilación Facial</option>
          <option>Depilación Corporal</option>
        </optgroup>
        <optgroup label="── Cursos ──">
          <option>Curso Clásico & Soft Volumen – desde $650</option>
          <option>Curso Volumen Ruso & Mega Volumen – desde $650</option>
        </optgroup>
      </select>
    </div>
    <div class="form-group"><label>Fecha Preferida</label><input type="date" /></div>
    <div class="form-group"><label>Mensaje o Notas (opcional)</label><textarea placeholder="¿Tienes alguna pregunta o preferencia especial?"></textarea></div>
    <button class="form-submit">Solicitar Cita →</button>
    <p class="form-note">Te confirmaremos tu cita en menos de 24 horas 🌸</p>
  </div>
</div>
```

  </section>

  <!-- FOOTER -->

  <footer>
    <div class="footer-logo">Lexy's <span>Studio</span></div>
    <div class="footer-copy">© 2025 Lexy's Studio · Juncos, Puerto Rico · Belleza Premium</div>
    <div class="footer-socials">
      <a href="#" title="Instagram">ig</a>
      <a href="#" title="WhatsApp">wa</a>
      <a href="#" title="Facebook">fb</a>
    </div>
  </footer>

</body>
</html>