doctype html   ejejf fnw lnfnwl 
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Independent designer and writer creating thoughtful websites and creative work.">
  <title>Luca J. Davis — Designer & Writer</title>

  <style>
    :root {
      color-scheme: light;
      --paper: #f7f6f2;
      --ink: #20201e;
      --muted: #74736d;
      --line: #deddd6;
      --accent: #425d4a;
      --width: 1080px;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font: 16px/1.6 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    a { color: inherit; }

    .page {
      width: min(var(--width), calc(100% - 48px));
      margin: 0 auto;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 28px 0;
      border-bottom: 1px solid var(--line);
    }

    .brand {
      font-weight: 650;
      letter-spacing: -0.03em;
      text-decoration: none;
    }

    nav {
      display: flex;
      gap: 24px;
      font-size: 14px;
    }

    nav a { text-decoration: none; }
    nav a:hover, .text-link:hover { color: var(--accent); }

    .hero {
      padding: clamp(72px, 13vw, 150px) 0 100px;
      max-width: 780px;
    }

    .eyebrow {
      margin: 0 0 20px;
      color: var(--accent);
      font-size: 12px;
      font-weight: 700;
      letter-spacing: .13em;
      text-transform: uppercase;
    }

    h1 {
      max-width: 760px;
      margin: 0;
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(46px, 8vw, 88px);
      font-weight: 400;
      letter-spacing: -.055em;
      line-height: 1.02;
    }

    .intro {
      max-width: 560px;
      margin: 26px 0 30px;
      color: var(--muted);
      font-size: 18px;
    }

    .button {
      display: inline-block;
      padding: 12px 18px;
      border: 1px solid var(--ink);
      border-radius: 2px;
      text-decoration: none;
      font-size: 14px;
      transition: background .2s, color .2s;
    }

    .button:hover {
      background: var(--ink);
      color: var(--paper);
    }

    section {
      padding: 34px 0 54px;
      border-top: 1px solid var(--line);
    }

    .section-heading {
      display: grid;
      grid-template-columns: 1fr 2fr;
      gap: 24px;
      margin-bottom: 24px;
    }

    h2 {
      margin: 0;
      font-family: Georgia, "Times New Roman", serif;
      font-size: 30px;
      font-weight: 400;
      letter-spacing: -.03em;
    }

    .section-heading p {
      max-width: 530px;
      margin: 3px 0 0;
      color: var(--muted);
    }

    .links {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      border-top: 1px solid var(--line);
    }

    .links a {
      padding: 20px 14px 20px 0;
      border-bottom: 1px solid var(--line);
      text-decoration: none;
      font-family: Georgia, "Times New Roman", serif;
      font-size: 20px;
    }

    .links a span {
      display: block;
      margin-top: 4px;
      color: var(--muted);
      font: 13px/1.5 system-ui, sans-serif;
    }

    .contact {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
    }

    .text-link {
      color: var(--accent);
      text-underline-offset: 4px;
    }

    footer {
      display: flex;
      justify-content: space-between;
      gap: 20px;
      padding: 22px 0 30px;
      border-top: 1px solid var(--line);
      color: var(--muted);
      font-size: 13px;
    }

    @media (max-width: 640px) {
      .page { width: min(100% - 32px, var(--width)); }
      header { align-items: flex-start; gap: 16px; }
      nav { flex-wrap: wrap; justify-content: flex-end; gap: 8px 14px; }
      .hero { padding: 82px 0 72px; }
      .section-heading { grid-template-columns: 1fr; gap: 8px; }
      .links { grid-template-columns: 1fr; }
      .contact, footer { align-items: flex-start; flex-direction: column; }
    }
  </style>
</head>

<body>
  <div class="page">
    <header>
      <a class="brand" href="#">Luca J. Davis</a>
      <nav aria-label="Main navigation">
        <a href="#work">Work</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section class="hero" aria-labelledby="hero-title">
        <p class="eyebrow">Designer · Writer · Portland, Oregon</p>
        <h1 id="hero-title">Thoughtful work for people with something to say.</h1>
        <p class="intro">
          I create clear, characterful websites and creative projects for
          writers, artists, and small businesses.
        </p>
        <a class="button" href="#work">Explore my work <span aria-hidden="true">↗</span></a>
      </section>

      <section id="work">
        <div class="section-heading">
          <h2>Selected work</h2>
          <p>A few ways I bring ideas to life, from custom websites to writing and women’s sports projects.</p>
        </div>

        <div class="links">
          <a href="#">Website design<span>Warm, practical sites built with Squarespace</span></a>
          <a href="#">Women’s sports<span>Visual storytelling, graphics, and basketball history</span></a>
          <a href="#">Writing & books<span>Essays, newsletters, and published work</span></a>
        </div>
      </section>

      <section id="about">
        <div class="section-heading">
          <h2>A little about me</h2>
          <p>
            I’m Luca—a designer, writer, and long-distance hiker. I like
            useful design, good stories, and work that feels distinctly human.
          </p>
        </div>
      </section>

      <section id="contact" class="contact">
        <div>
          <h2>Have a project in mind?</h2>
          <p class="intro">Tell me what you’re making and what you need.</p>
        </div>
        <a class="button" href="mailto:hello@example.com">Get in touch <span aria-hidden="true">↗</span></a>
      </section>
    </main>

    <footer>
      <span>© <span id="year"></span> Luca J. Davis</span>
      <span>Made with care in Portland, Oregon</span>
    </footer>
  </div>

  <script>
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>
</body>
</html>
