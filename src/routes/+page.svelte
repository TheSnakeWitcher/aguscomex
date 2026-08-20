<script>
  // ---------------------------------------------------------------
  // Agustina Comex — Despachante de Aduana
  // Migrado a Svelte 5 (runas). Identidad: azul / anaranjado / blanco.
  // ---------------------------------------------------------------

  let mobileNavOpen = $state(false);
  let activeSection = $state('top');
  let scrolled = $state(false);

  const navLinks = [
    { href: '#servicios', label: 'Servicios' },
    { href: '#proceso', label: 'Cómo trabajo' },
    { href: '#confianza', label: 'Por qué' },
    { href: '#contacto', label: 'Contacto' },
  ];

  const services = [
    {
      code: 'DES–01',
      title: 'Despacho de importación',
      text: 'Documentación, liquidación de tributos y gestión del retiro de tu mercadería en puerto o aeropuerto.',
      icon: 'import',
    },
    {
      code: 'DES–02',
      title: 'Despacho de exportación',
      text: 'Preparación y presentación de la documentación para que tu carga salga del país sin demoras evitables.',
      icon: 'export',
    },
    {
      code: 'CLA–03',
      title: 'Clasificación arancelaria',
      text: 'Determinación precisa de la posición NCM, para pagar lo que corresponde y evitar contingencias a futuro.',
      icon: 'tag',
    },
    {
      code: 'REG–04',
      title: 'Regímenes especiales',
      text: 'Admisión temporaria, zonas francas, drawback y otros regímenes que pueden reducir el costo de tu operación.',
      icon: 'shield',
    },
    {
      code: 'ASE–05',
      title: 'Asesoría en comercio exterior',
      text: 'Consultoría a medida si estás por importar o exportar por primera vez, o si querés ordenar tu operativa actual.',
      icon: 'compass',
    },
    {
      code: 'LOG–06',
      title: 'Coordinación logística',
      text: 'Seguimiento de la carga desde el origen hasta la entrega final, en contacto con tus proveedores de transporte.',
      icon: 'route',
    },
  ];

  const process = [
    { n: '01', title: 'Consulta inicial', text: 'Analizamos tu mercadería, origen, destino y plazos.' },
    { n: '02', title: 'Documentación', text: 'Reunimos factura, packing list, certificados y todo lo requerido.' },
    { n: '03', title: 'Clasificación y liquidación', text: 'Definimos la posición arancelaria y calculamos los tributos.' },
    { n: '04', title: 'Presentación aduanera', text: 'Se presenta la declaración ante la Dirección Nacional de Aduanas.' },
    { n: '05', title: 'Retiro y entrega', text: 'Coordinamos el retiro y la entrega en el destino final.' },
  ];

  const trust = [
    {
      title: 'Matriculada',
      text: 'Habilitada ante la Dirección Nacional de Aduanas para operar en tu nombre.',
      icon: 'badge',
    },
    {
      title: 'Comunicación directa',
      text: 'Hablás conmigo, no con una mesa de entrada. Te aviso en cada etapa del despacho.',
      icon: 'chat',
    },
    {
      title: 'Seguimiento de punta a punta',
      text: 'Del primer contacto hasta que la mercadería está en tus manos, con estado siempre visible.',
      icon: 'pulse',
    },
  ];

  const sectors = [
    'Pymes importadoras',
    'E-commerce',
    'Industria y manufactura',
    'Exportadores agro',
    'Primeras importaciones',
  ];

  // --- Contact form state ---
  let formData = $state({ nombre: '', email: '', mensaje: '' });
  let formStatus = $state('idle'); // idle | sending | sent

  const formValid = $derived(
    formData.nombre.trim().length > 1 &&
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email) &&
    formData.mensaje.trim().length > 3
  );

  function handleSubmit(e) {
    e.preventDefault();
    if (!formValid || formStatus === 'sending') return;
    formStatus = 'sending';
    setTimeout(() => {
      formStatus = 'sent';
    }, 700);
  }

  // --- Scroll spy + sticky header shadow ---
  $effect(() => {
    const ids = ['top', ...navLinks.map((l) => l.href.slice(1))];
    const sections = ids
      .map((id) => document.getElementById(id))
      .filter(Boolean);

    const io = new IntersectionObserver(
      (entries) => {
        for (const entry of entries) {
          if (entry.isIntersecting) {
            activeSection = entry.target.id;
          }
        }
      },
      { rootMargin: '-40% 0px -50% 0px', threshold: 0 }
    );
    sections.forEach((s) => io.observe(s));

    const onScroll = () => {
      scrolled = window.scrollY > 8;
    };
    window.addEventListener('scroll', onScroll, { passive: true });
    onScroll();

    return () => {
      io.disconnect();
      window.removeEventListener('scroll', onScroll);
    };
  });

  // --- Scroll-reveal action ---
  function reveal(node, opts = {}) {
    const delay = opts.delay ?? 0;
    node.style.setProperty('--reveal-delay', `${delay}ms`);
    node.classList.add('reveal');
    const io = new IntersectionObserver(
      (entries) => {
        for (const entry of entries) {
          if (entry.isIntersecting) {
            node.classList.add('is-visible');
            io.unobserve(node);
          }
        }
      },
      { threshold: 0.15 }
    );
    io.observe(node);
    return { destroy: () => io.disconnect() };
  }

  function closeMobileNav() {
    mobileNavOpen = false;
  }
</script>

<svelte:head>
  <title>Agustina Comex — Despachante de Aduana</title>
  <meta name="description" content="Despacho aduanero, clasificación arancelaria y asesoría en comercio exterior. Importación y exportación sin fricciones." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link
    href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<div class="site">

  <header class="topbar" class:scrolled>
    <div class="topbar-inner container">
      <a class="brandmark" href="#top">
        <span class="brand-mark" aria-hidden="true">
          <svg viewBox="0 0 40 40" width="34" height="34">
            <defs>
              <linearGradient id="brandGrad" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="var(--blue-500)" />
                <stop offset="100%" stop-color="var(--orange-500)" />
              </linearGradient>
            </defs>
            <circle cx="20" cy="20" r="18" fill="none" stroke="url(#brandGrad)" stroke-width="2.4" />
            <path d="M12 22 L18 13 L23 20 L28 12" fill="none" stroke="url(#brandGrad)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </span>
        Agustina Comex
      </a>

      <nav class="mainnav" aria-label="Navegación principal">
        {#each navLinks as link}
          <a href={link.href} class:active={activeSection === link.href.slice(1)}>{link.label}</a>
        {/each}
      </nav>

      <div class="topbar-actions">
        <a class="btn btn-primary btn-sm" href="https://wa.me/598000000000" target="_blank" rel="noopener">
          WhatsApp
        </a>
        <button
          class="nav-toggle"
          class:open={mobileNavOpen}
          aria-label="Abrir menú"
          aria-expanded={mobileNavOpen}
          onclick={() => (mobileNavOpen = !mobileNavOpen)}
        >
          <span></span><span></span><span></span>
        </button>
      </div>
    </div>

    {#if mobileNavOpen}
      <div class="mobile-nav" role="dialog" aria-modal="true">
        {#each navLinks as link}
          <a href={link.href} onclick={closeMobileNav}>{link.label}</a>
        {/each}
        <a class="btn btn-primary" href="https://wa.me/598000000000" target="_blank" rel="noopener" onclick={closeMobileNav}>
          Escribime por WhatsApp
        </a>
      </div>
    {/if}
  </header>

  <section class="hero" id="top">
    <div class="hero-glow" aria-hidden="true"></div>
    <div class="container hero-grid">
      <div class="hero-copy" use:reveal>
        <span class="eyebrow on-dark">Despachante de Aduana · Comercio Exterior</span>
        <!-- <h1>Que tu carga cruce la frontera <span class="accent-text">sin fricciones.</span></h1> -->
        <h1 >Que tu carga <span class="accent-text">cruce</span> la frontera <span class="accent-text">sin fricciones.</span></h1>
        <p class="lede">
          Gestiono el despacho aduanero, la clasificación arancelaria y la documentación de tu
          importación o exportación, de punta a punta y en lenguaje claro.
        </p>
        <div class="cta-row">
          <a class="btn btn-primary btn-lg" href="https://wa.me/598000000000" target="_blank" rel="noopener">
            Escribime por WhatsApp
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 6l6 6-6 6" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </a>
          <a class="btn btn-ghost btn-lg" href="https://www.instagram.com/agustina.comex/" target="_blank" rel="noopener">
            @agustina.comex en Instagram
          </a>
        </div>

        <div class="hero-stats">
          <div class="stat">
            <span class="stat-num">24 hs</span>
            <span class="stat-label">tiempo de respuesta</span>
          </div>
          <div class="stat-divider" aria-hidden="true"></div>
          <div class="stat">
            <span class="stat-num">5</span>
            <span class="stat-label">etapas, siempre trazadas</span>
          </div>
          <div class="stat-divider" aria-hidden="true"></div>
          <div class="stat">
            <span class="stat-num">100%</span>
            <span class="stat-label">gestión directa</span>
          </div>
        </div>
      </div>

      <div class="hero-visual" use:reveal={{ delay: 120 }}>
        <svg viewBox="0 0 420 420" class="route-art" role="img" aria-label="Ruta de comercio exterior entre origen y destino">
          <defs>
            <linearGradient id="routeGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#5FA0FF" />
              <stop offset="55%" stop-color="#FF9556" />
              <stop offset="100%" stop-color="#FF7A33" />
            </linearGradient>
            <radialGradient id="nodeGlowBlue" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="#5FA0FF" stop-opacity="0.55" />
              <stop offset="100%" stop-color="#5FA0FF" stop-opacity="0" />
            </radialGradient>
            <radialGradient id="nodeGlowOrange" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="#FF9556" stop-opacity="0.55" />
              <stop offset="100%" stop-color="#FF9556" stop-opacity="0" />
            </radialGradient>
          </defs>

          <circle cx="210" cy="210" r="188" fill="none" stroke="rgba(255,255,255,0.10)" stroke-width="1" />
          <circle cx="210" cy="210" r="150" fill="none" stroke="rgba(255,255,255,0.08)" stroke-width="1" stroke-dasharray="2 8" />

          <circle cx="86" cy="270" r="46" fill="url(#nodeGlowBlue)" />
          <circle cx="330" cy="140" r="46" fill="url(#nodeGlowOrange)" />

          <path
            id="tradeRoute"
            d="M86,270 C150,180 240,300 330,140"
            fill="none"
            stroke="url(#routeGrad)"
            stroke-width="2.5"
            stroke-linecap="round"
            stroke-dasharray="6 8"
            class="route-path"
          />

          <circle cx="86" cy="270" r="7" fill="#EAF2FF" />
          <circle cx="86" cy="270" r="7" fill="none" stroke="#5FA0FF" stroke-width="2" />
          <text x="86" y="304" text-anchor="middle" class="node-label">ORIGEN</text>

          <circle cx="330" cy="140" r="7" fill="#FFF3EA" />
          <circle cx="330" cy="140" r="7" fill="none" stroke="#FF7A33" stroke-width="2" />
          <text x="330" y="120" text-anchor="middle" class="node-label">DESTINO</text>

          <g class="mover">
            <circle r="5.5" fill="#ffffff" />
            <circle r="10" fill="none" stroke="#ffffff" stroke-width="1" opacity="0.5" />
            <animateMotion dur="3.4s" repeatCount="indefinite" rotate="auto">
              <mpath href="#tradeRoute" />
            </animateMotion>
          </g>

          <text x="210" y="392" text-anchor="middle" class="stamp-caption">MONTEVIDEO · URUGUAY</text>
        </svg>
      </div>
    </div>
  </section>

  <section class="section services" id="servicios">
    <div class="container">
      <div class="section-head" use:reveal>
        <div>
          <span class="eyebrow">Qué hago</span>
          <h2>En qué te acompaño</h2>
        </div>
        <p class="meta">Cada gestión, documentada y seguida de cerca — como corresponde en aduana.</p>
      </div>

      <div class="services-grid">
        {#each services as s, i}
          <article class="service-card" use:reveal={{ delay: i * 60 }}>
            <div class="service-top">
              <span class="service-icon" aria-hidden="true">
                {#if s.icon === 'import'}
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M12 3v12m0 0l-4-4m4 4l4-4M4 17v2a2 2 0 002 2h12a2 2 0 002-2v-2" stroke-linecap="round" stroke-linejoin="round"/></svg>
                {:else if s.icon === 'export'}
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M12 21V9m0 0l-4 4m4-4l4 4M4 7V5a2 2 0 012-2h12a2 2 0 012 2v2" stroke-linecap="round" stroke-linejoin="round"/></svg>
                {:else if s.icon === 'tag'}
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M20.5 12.5L12 21l-9-9L12 3h8.5v8.5z" stroke-linejoin="round"/><circle cx="16" cy="8" r="1.4" fill="currentColor" stroke="none"/></svg>
                {:else if s.icon === 'shield'}
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M12 2l8 4v6c0 5-3.5 8.5-8 10-4.5-1.5-8-5-8-10V6l8-4z" stroke-linejoin="round"/></svg>
                {:else if s.icon === 'compass'}
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><circle cx="12" cy="12" r="9"/><path d="M15 9l-2 6-6 2 2-6 6-2z" stroke-linejoin="round"/></svg>
                {:else}
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M3 12h4l3 8 4-16 3 8h4" stroke-linecap="round" stroke-linejoin="round"/></svg>
                {/if}
              </span>
              <span class="service-code">{s.code}</span>
            </div>
            <h3>{s.title}</h3>
            <p>{s.text}</p>
          </article>
        {/each}
      </div>
    </div>
  </section>

  <section class="section process" id="proceso">
    <div class="hero-glow secondary" aria-hidden="true"></div>
    <div class="container">
      <div class="section-head" use:reveal>
        <div>
          <span class="eyebrow on-dark">Recorrido de una operación</span>
          <h2 class="on-dark">Cómo trabajo</h2>
        </div>
        <p class="meta on-dark">Cinco etapas, siempre en ese orden — sin atajos que después salen caros.</p>
      </div>

      <div class="timeline">
        <svg class="timeline-line" viewBox="0 0 1000 40" preserveAspectRatio="none" aria-hidden="true">
          <defs>
            <linearGradient id="timelineGrad" x1="0" y1="0" x2="1" y2="0">
              <stop offset="0%" stop-color="#5FA0FF" />
              <stop offset="100%" stop-color="#FF7A33" />
            </linearGradient>
          </defs>
          <path d="M0,20 C 150,0 250,40 400,20 C 550,0 650,40 800,20 C 900,8 950,20 1000,20" fill="none" stroke="url(#timelineGrad)" stroke-width="1.5" stroke-dasharray="1 9" stroke-linecap="round" />
        </svg>

        {#each process as step, i}
          <div class="tl-step" use:reveal={{ delay: i * 90 }}>
            <div class="tl-num">{step.n}</div>
            <h3>{step.title}</h3>
            <p>{step.text}</p>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <section class="section trust" id="confianza">
    <div class="container">
      <div class="section-head" use:reveal>
        <div>
          <span class="eyebrow">Credenciales</span>
          <h2>Por qué trabajar conmigo</h2>
        </div>
      </div>

      <div class="trust-grid">
        {#each trust as t, i}
          <div class="trust-card" use:reveal={{ delay: i * 80 }}>
            <span class="trust-icon" aria-hidden="true">
              {#if t.icon === 'badge'}
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 2l8 4v6c0 5-3.5 8.5-8 10-4.5-1.5-8-5-8-10V6l8-4z"/><path d="M9 12l2 2 4-4" stroke-linecap="round" stroke-linejoin="round"/></svg>
              {:else if t.icon === 'chat'}
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M21 12a8 8 0 01-8 8H8l-5 3 1.5-5A8 8 0 1121 12z" stroke-linejoin="round"/></svg>
              {:else}
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M3 12h4l3 8 4-16 3 8h4" stroke-linecap="round" stroke-linejoin="round"/></svg>
              {/if}
            </span>
            <h3>{t.title}</h3>
            <p>{t.text}</p>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <section class="sectors">
    <div class="container sectors-inner">
      <span class="sectors-label">Trabajo con</span>
      <div class="sectors-list">
        {#each sectors as sector}
          <span class="sector-chip">{sector}</span>
        {/each}
      </div>
    </div>
  </section>

  <section class="section contact" id="contacto">
    <div class="container contact-grid">
      <div class="contact-info" use:reveal>
        <span class="eyebrow">Contacto</span>
        <h2>Empecemos con tu operación</h2>
        <p class="lede">Contame qué necesitás importar o exportar y te respondo con los próximos pasos.</p>

        <ul class="contact-list">
          <li>
            <span class="k">WhatsApp</span>
            <a href="https://wa.me/598000000000" target="_blank" rel="noopener">+598 00 000 000</a>
          </li>
          <li>
            <span class="k">Email</span>
            <a href="mailto:agustina@comex.com.uy">agustina@comex.com.uy</a>
          </li>
          <li>
            <span class="k">Instagram</span>
            <a href="https://www.instagram.com/agustina.comex/" target="_blank" rel="noopener">@agustina.comex</a>
          </li>
          <li>
            <span class="k">Zona</span>
            <span>Montevideo, Uruguay</span>
          </li>
        </ul>
      </div>

      <form class="declaration" use:reveal={{ delay: 100 }} onsubmit={handleSubmit}>
        <span class="form-tag">Formulario</span>

        <div class="field">
          <label for="f-nombre">Nombre y empresa</label>
          <input id="f-nombre" type="text" placeholder="Nombre / razón social" bind:value={formData.nombre} required />
        </div>
        <div class="field">
          <label for="f-email">Email</label>
          <input id="f-email" type="email" placeholder="tu@email.com" bind:value={formData.email} required />
        </div>
        <div class="field">
          <label for="f-msg">Contame tu operación</label>
          <textarea id="f-msg" placeholder="Qué mercadería, desde dónde, con qué urgencia…" bind:value={formData.mensaje} required></textarea>
        </div>

        <div class="submit-row">
          <button type="submit" class="btn btn-primary" disabled={!formValid || formStatus !== 'idle'}>
            {#if formStatus === 'sending'}
              Enviando…
            {:else if formStatus === 'sent'}
              Enviado ✓
            {:else}
              Enviar consulta
            {/if}
          </button>
          <span class="form-note">Respondo en menos de 24&nbsp;hs hábiles</span>
        </div>
      </form>
    </div>
  </section>

  <footer>
    <div class="container">
      <div class="footer-top">
        <div class="footer-brand">
          <svg viewBox="0 0 40 40" width="34" height="34" aria-hidden="true">
            <circle cx="20" cy="20" r="18" fill="none" stroke="url(#brandGrad)" stroke-width="2.4" />
            <path d="M12 22 L18 13 L23 20 L28 12" fill="none" stroke="url(#brandGrad)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
          <span>Agustina Comex</span>
        </div>
        <div class="footer-links">
          <a href="#servicios">Servicios</a>
          <a href="#proceso">Cómo trabajo</a>
          <a href="https://www.instagram.com/agustina.comex/" target="_blank" rel="noopener">Instagram</a>
        </div>
      </div>
      <div class="footer-bottom">
        <span>© 2026 Agustina Comex — Despachante de Aduana</span>
        <span>Montevideo, Uruguay</span>
      </div>
    </div>
  </footer>
</div>

<style>
  :global(:root) {
    /* --- Paleta: azul / anaranjado / blanco --- */
    --blue-900: #08234f;
    --blue-800: #0d2f6e;
    --blue-700: #123f92;
    --blue-600: #1a51b8;
    --blue-500: #2f6fed;
    --blue-100: #eaf1ff;

    --orange-600: #e35a12;
    --orange-500: #ff7a33;
    --orange-400: #ff9556;
    --orange-100: #fff1e6;

    --white: #ffffff;
    --paper: #f6f9ff;
    --ink: #0b1b2e;
    --muted: #55647c;

    --line: rgba(11, 40, 92, 0.10);
    --line-strong: rgba(11, 40, 92, 0.18);

    --shadow-sm: 0 2px 12px rgba(9, 30, 74, 0.06);
    --shadow-md: 0 16px 40px rgba(9, 30, 74, 0.12);
    --shadow-lg: 0 24px 60px rgba(9, 30, 74, 0.18);
    --shadow-glow: 0 12px 32px rgba(255, 122, 51, 0.32);

    --radius-lg: 22px;
    --radius: 16px;
    --radius-sm: 10px;

    --display: 'Space Grotesk', 'Inter', sans-serif;
    --sans: 'Inter', -apple-system, sans-serif;
    --mono: 'JetBrains Mono', ui-monospace, monospace;
  }

  :global(*) { margin: 0; padding: 0; box-sizing: border-box; }
  :global(html) { scroll-behavior: smooth; }
  :global(body) {
    background: var(--paper);
    color: var(--ink);
    font-family: var(--sans);
    line-height: 1.55;
    -webkit-font-smoothing: antialiased;
  }
  :global(img, svg) { display: block; max-width: 100%; }
  :global(a) { color: inherit; }
  :global(::selection) { background: var(--orange-400); color: var(--blue-900); }
  :global(:focus-visible) { outline: 2px solid var(--orange-500); outline-offset: 3px; border-radius: 4px; }

  .site { overflow-x: clip; }
  .container { max-width: 1160px; margin: 0 auto; padding: 0 28px; }
  section { position: relative; }

  .eyebrow {
    font-family: var(--mono);
    font-size: 12.5px;
    letter-spacing: .12em;
    text-transform: uppercase;
    color: var(--orange-600);
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }
  .eyebrow::before {
    content: "";
    width: 18px; height: 1.5px;
    background: linear-gradient(90deg, var(--blue-500), var(--orange-500));
    display: inline-block;
  }
  .eyebrow.on-dark { color: var(--orange-400); }
    
  h1 {
       font-family: var(--display); font-weight: 600; letter-spacing: -0.01em; color: #cfdbf5; 
  }

  /* h1, h2, h3 { font-family: var(--display); font-weight: 600; letter-spacing: -0.01em; color: var(--blue-900); } */
  h2, h3 { font-family: var(--display); font-weight: 600; letter-spacing: -0.01em; color: var(--blue-900); }
  .on-dark h1, .on-dark h2, .on-dark h3, h1.on-dark, h2.on-dark { color: var(--white); }
  p { color: var(--muted); }
  .on-dark p, p.on-dark { color: #c7d6f2; }

  .accent-text {
    background: linear-gradient(100deg, var(--orange-400), var(--orange-600));
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
  }

  /* ---------- reveal-on-scroll ---------- */
  :global(.reveal) {
    opacity: 0;
    transform: translateY(18px);
    transition: opacity .7s cubic-bezier(.2,.7,.2,1), transform .7s cubic-bezier(.2,.7,.2,1);
    transition-delay: var(--reveal-delay, 0ms);
  }
  :global(.reveal.is-visible) { opacity: 1; transform: translateY(0); }
  @media (prefers-reduced-motion: reduce) {
    :global(.reveal) { opacity: 1; transform: none; transition: none; }
  }

  /* ---------- topbar ---------- */
  header.topbar {
    position: sticky; top: 0; z-index: 50;
    background: rgba(8, 35, 79, 0.72);
    backdrop-filter: blur(14px) saturate(140%);
    border-bottom: 1px solid rgba(255,255,255,0.08);
    transition: box-shadow .3s ease, background .3s ease;
  }
  header.topbar.scrolled {
    background: rgba(8, 35, 79, 0.92);
    box-shadow: 0 8px 30px rgba(4, 16, 40, 0.35);
  }
  .topbar-inner { display: flex; align-items: center; justify-content: space-between; padding: 14px 28px; }
  .brandmark {
    display: flex; align-items: center; gap: 10px;
    font-family: var(--display); font-weight: 600; font-size: 18px; color: var(--white);
    text-decoration: none;
  }
  nav.mainnav { display: flex; gap: 8px; }
  nav.mainnav a {
    font-family: var(--sans); font-size: 14px; font-weight: 500;
    color: #b9c9e8; text-decoration: none;
    padding: 8px 14px; border-radius: 999px;
    transition: color .2s ease, background .2s ease;
  }
  nav.mainnav a:hover { color: var(--white); background: rgba(255,255,255,0.06); }
  nav.mainnav a.active { color: var(--white); background: rgba(255,122,51,0.16); }

  .topbar-actions { display: flex; align-items: center; gap: 14px; }

  .nav-toggle {
    display: none; width: 38px; height: 34px;
    background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.14);
    border-radius: 10px; cursor: pointer;
    flex-direction: column; align-items: center; justify-content: center; gap: 4px;
  }
  .nav-toggle span { width: 16px; height: 1.6px; background: var(--white); transition: transform .25s ease, opacity .25s ease; }
  .nav-toggle.open span:nth-child(1) { transform: translateY(5.6px) rotate(45deg); }
  .nav-toggle.open span:nth-child(2) { opacity: 0; }
  .nav-toggle.open span:nth-child(3) { transform: translateY(-5.6px) rotate(-45deg); }

  .mobile-nav {
    display: none;
  }

  /* ---------- buttons ---------- */
  .btn {
    display: inline-flex; align-items: center; gap: 9px;
    font-family: var(--sans); font-size: 14.5px; font-weight: 600;
    text-decoration: none; padding: 13px 22px;
    border-radius: 999px; border: 1px solid transparent;
    cursor: pointer;
    transition: transform .2s cubic-bezier(.2,.8,.2,1), box-shadow .25s ease, background .25s ease, border-color .2s ease, opacity .2s ease;
  }
  .btn:hover { transform: translateY(-2px); }
  .btn:active { transform: translateY(0); }
  .btn-sm { padding: 9px 16px; font-size: 13.5px; }
  .btn-lg { padding: 15px 26px; font-size: 15px; }
  .btn-primary {
    background: linear-gradient(120deg, var(--orange-500), var(--orange-600));
    color: var(--white);
    box-shadow: var(--shadow-glow);
  }
  .btn-primary:hover { box-shadow: 0 16px 40px rgba(255,122,51,0.42); }
  .btn-primary:disabled { opacity: .55; box-shadow: none; cursor: not-allowed; transform: none; }
  .btn-ghost { border-color: rgba(255,255,255,0.28); color: var(--white); background: rgba(255,255,255,0.04); }
  .btn-ghost:hover { border-color: var(--orange-400); color: var(--orange-400); background: rgba(255,255,255,0.08); }

  /* ---------- hero ---------- */
  .hero {
    background:
      radial-gradient(900px 480px at 85% -8%, rgba(255,122,51,0.16), transparent 62%),
      radial-gradient(700px 420px at -6% 110%, rgba(47,111,237,0.30), transparent 60%),
      linear-gradient(165deg, var(--blue-900) 0%, var(--blue-700) 62%, var(--blue-600) 100%);
    color: var(--white);
    padding: 108px 0 96px;
    overflow: hidden;
  }
  .hero-glow {
    position: absolute; inset: 0; pointer-events: none;
    background: radial-gradient(600px 300px at 50% 0%, rgba(95,160,255,0.16), transparent 70%);
  }
  .hero-glow.secondary { background: radial-gradient(700px 340px at 50% 30%, rgba(255,122,51,0.10), transparent 70%); }

  .hero-grid { display: grid; grid-template-columns: 1.08fr 0.92fr; gap: 48px; align-items: center; position: relative; z-index: 1; }
  .hero h1 { font-size: clamp(38px, 4.6vw, 58px); line-height: 1.08; margin: 20px 0 22px; max-width: 15.5ch; }
  .hero p.lede { font-size: 18px; max-width: 46ch; margin-bottom: 32px; color: #cfdbf5; }
  .cta-row { display: flex; flex-wrap: wrap; gap: 14px; align-items: center; margin-bottom: 44px; }

  .hero-stats { display: flex; align-items: center; gap: 22px; flex-wrap: wrap; }
  .stat { display: flex; flex-direction: column; gap: 3px; }
  .stat-num { font-family: var(--display); font-size: 22px; font-weight: 700; color: var(--white); }
  .stat-label { font-family: var(--mono); font-size: 11px; letter-spacing: .05em; text-transform: uppercase; color: #9fb3da; }
  .stat-divider { width: 1px; height: 30px; background: rgba(255,255,255,0.16); }

  .hero-visual { display: flex; justify-content: center; }
  .route-art { width: min(420px, 92vw); }
  .route-path { animation: dashflow 3.4s linear infinite; }
  @keyframes dashflow { to { stroke-dashoffset: -140; } }
  .node-label {
    font-family: var(--mono); font-size: 10px; letter-spacing: .12em;
    fill: #cfdbf5;
  }
  .stamp-caption {
    font-family: var(--mono); font-size: 10.5px; letter-spacing: .18em; fill: rgba(255,255,255,0.35);
  }
  .mover circle:first-child { filter: drop-shadow(0 0 6px rgba(255,255,255,0.8)); }

  /* ---------- section shells ---------- */
  .section { padding: 104px 0; }
  .section-head { display: flex; justify-content: space-between; align-items: flex-end; gap: 24px; margin-bottom: 52px; flex-wrap: wrap; }
  .section-head h2 { font-size: clamp(28px, 3.2vw, 38px); margin-top: 10px; }
  .section-head .meta { font-family: var(--sans); font-size: 14.5px; color: var(--muted); text-align: right; max-width: 30ch; }
  .section-head .meta.on-dark { color: #a9bde3; }

  /* ---------- services ---------- */
  .services { background: var(--paper); }
  .services-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
  .service-card {
    background: var(--white);
    border: 1px solid var(--line);
    border-radius: var(--radius-lg);
    padding: 30px 26px;
    position: relative;
    overflow: hidden;
    box-shadow: var(--shadow-sm);
    transition: transform .3s cubic-bezier(.2,.8,.2,1), box-shadow .3s ease, border-color .3s ease;
  }
  .service-card::before {
    content: "";
    position: absolute; inset: 0 0 auto 0; height: 3px;
    background: linear-gradient(90deg, var(--blue-500), var(--orange-500));
    opacity: 0; transition: opacity .3s ease;
  }
  .service-card:hover {
    transform: translateY(-6px);
    box-shadow: var(--shadow-md);
    border-color: transparent;
  }
  .service-card:hover::before { opacity: 1; }
  .service-top { display: flex; align-items: center; justify-content: space-between; margin-bottom: 22px; }
  .service-icon {
    width: 44px; height: 44px; border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    background: linear-gradient(135deg, var(--blue-100), var(--orange-100));
    color: var(--blue-700);
  }
  .service-icon svg { width: 22px; height: 22px; }
  .service-code { font-family: var(--mono); font-size: 11.5px; color: var(--muted); letter-spacing: .06em; }
  .service-card h3 { font-size: 19px; font-weight: 600; margin-bottom: 8px; }
  .service-card p { font-size: 14.5px; max-width: 40ch; }

  /* ---------- process ---------- */
  .process { background: linear-gradient(180deg, var(--blue-900), var(--blue-800)); color: var(--white); }
  .timeline { display: grid; grid-template-columns: repeat(5, 1fr); gap: 20px; position: relative; padding-top: 6px; }
  .timeline-line { position: absolute; top: -6px; left: 0; right: 0; width: 100%; height: 40px; z-index: 0; }
  .tl-step { position: relative; z-index: 1; }
  .tl-num {
    width: 40px; height: 40px; border-radius: 12px;
    background: linear-gradient(135deg, rgba(95,160,255,0.18), rgba(255,149,86,0.18));
    border: 1px solid rgba(255,255,255,0.14);
    color: var(--orange-400);
    display: flex; align-items: center; justify-content: center;
    font-family: var(--mono); font-size: 13px; font-weight: 500;
    margin-bottom: 20px;
  }
  .tl-step h3 { font-size: 16.5px; color: var(--white); font-weight: 600; margin-bottom: 8px; }
  .tl-step p { font-size: 13.5px; color: #aebfe2; }

  /* ---------- trust ---------- */
  .trust { background: var(--paper); }
  .trust-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
  .trust-card {
    background: linear-gradient(180deg, var(--white), #fbfcff);
    border: 1px solid var(--line);
    border-radius: var(--radius-lg);
    padding: 34px 30px;
    box-shadow: var(--shadow-sm);
    transition: transform .3s ease, box-shadow .3s ease;
  }
  .trust-card:hover { transform: translateY(-4px); box-shadow: var(--shadow-md); }
  .trust-icon {
    width: 40px; height: 40px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    background: linear-gradient(135deg, var(--blue-500), var(--orange-500));
    color: var(--white);
    margin-bottom: 20px;
  }
  .trust-icon svg { width: 19px; height: 19px; }
  .trust-card h3 { font-size: 18px; margin-bottom: 10px; font-weight: 600; }
  .trust-card p { font-size: 14.5px; }

  /* ---------- sectors ---------- */
  .sectors { background: var(--blue-900); color: var(--white); padding: 38px 0; }
  .sectors-inner { display: flex; align-items: center; gap: 26px; flex-wrap: wrap; justify-content: space-between; }
  .sectors-label { font-family: var(--mono); font-size: 12px; letter-spacing: .1em; color: var(--orange-400); text-transform: uppercase; }
  .sectors-list { display: flex; gap: 12px; flex-wrap: wrap; }
  .sector-chip {
    font-family: var(--sans); font-size: 13.5px; font-weight: 500;
    border: 1px solid rgba(255,255,255,0.16);
    background: rgba(255,255,255,0.04);
    padding: 9px 18px; border-radius: 999px; color: #dbe6fb;
    transition: border-color .2s ease, color .2s ease, background .2s ease;
  }
  .sector-chip:hover { border-color: var(--orange-400); color: var(--white); background: rgba(255,122,51,0.10); }

  /* ---------- contact ---------- */
  .contact { background: var(--paper); }
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; }
  .contact-info h2 { font-size: clamp(26px, 3vw, 36px); margin-bottom: 18px; }
  .contact-info p.lede { font-size: 16px; max-width: 40ch; margin-bottom: 30px; }
  .contact-list { list-style: none; }
  .contact-list li { display: flex; gap: 14px; align-items: center; padding: 16px 0; border-top: 1px solid var(--line); font-size: 15px; }
  .contact-list li:last-child { border-bottom: 1px solid var(--line); }
  .contact-list .k { font-family: var(--mono); font-size: 11.5px; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); width: 100px; flex: none; }
  .contact-list a { text-decoration: none; border-bottom: 1px solid var(--line-strong); padding-bottom: 1px; transition: border-color .2s ease, color .2s ease; }
  .contact-list a:hover { border-color: var(--orange-500); color: var(--orange-600); }

  form.declaration {
    background: linear-gradient(165deg, var(--blue-900), var(--blue-700));
    border-radius: var(--radius-lg);
    padding: 38px;
    position: relative;
    box-shadow: var(--shadow-lg);
  }
  .form-tag {
    position: absolute; top: 20px; right: 24px;
    font-family: var(--mono); font-size: 10.5px; letter-spacing: .16em;
    color: rgba(255,255,255,0.4); text-transform: uppercase;
  }
  form.declaration .field { margin-bottom: 20px; }
  form.declaration label {
    display: block; font-family: var(--mono); font-size: 11px; letter-spacing: .08em;
    text-transform: uppercase; color: #a9c0e8; margin-bottom: 8px;
  }
  form.declaration input, form.declaration textarea {
    width: 100%; background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.14);
    border-radius: 10px;
    color: var(--white); font-family: var(--sans); font-size: 15px; padding: 12px 14px;
    transition: border-color .2s ease, background .2s ease, box-shadow .2s ease;
  }
  form.declaration input::placeholder, form.declaration textarea::placeholder { color: #7488ad; }
  form.declaration input:focus, form.declaration textarea:focus {
    border-color: var(--orange-400); outline: none; background: rgba(255,255,255,0.08);
    box-shadow: 0 0 0 4px rgba(255,122,51,0.14);
  }
  form.declaration textarea { resize: vertical; min-height: 90px; }
  form.declaration .submit-row { display: flex; align-items: center; justify-content: space-between; margin-top: 26px; flex-wrap: wrap; gap: 12px; }
  .form-note { font-family: var(--mono); font-size: 10.5px; color: #92a7cc; }

  /* ---------- footer ---------- */
  footer { background: var(--blue-900); color: #9fb0d8; padding: 54px 0 30px; }
  .footer-top { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 24px; margin-bottom: 34px; }
  .footer-brand { display: flex; align-items: center; gap: 12px; }
  .footer-brand span { font-family: var(--display); font-weight: 600; font-size: 18px; color: var(--white); }
  .footer-links { display: flex; gap: 24px; }
  .footer-links a { text-decoration: none; font-size: 13.5px; color: #9fb0d8; transition: color .2s ease; }
  .footer-links a:hover { color: var(--orange-400); }
  .footer-bottom {
    display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px;
    font-family: var(--mono); font-size: 11px; color: #6b80a8;
    padding-top: 22px; border-top: 1px solid rgba(255,255,255,0.08);
  }

  /* ---------- responsive ---------- */
  @media (max-width: 960px) {
    .services-grid { grid-template-columns: repeat(2, 1fr); }
  }

  @media (max-width: 880px) {
    nav.mainnav { display: none; }
    .nav-toggle { display: flex; }
    .mobile-nav {
      display: flex; flex-direction: column; gap: 4px;
      padding: 14px 28px 20px;
      background: rgba(8,35,79,0.98);
      border-top: 1px solid rgba(255,255,255,0.08);
    }
    .mobile-nav a {
      font-size: 15px; font-weight: 500; color: #dbe6fb;
      text-decoration: none; padding: 12px 4px;
      border-bottom: 1px solid rgba(255,255,255,0.06);
    }
    .mobile-nav .btn { margin-top: 12px; justify-content: center; }

    .hero-grid { grid-template-columns: 1fr; gap: 44px; }
    .hero-visual { order: -1; }
    .route-art { width: min(320px, 78vw); }
    .services-grid { grid-template-columns: 1fr; }
    .timeline { grid-template-columns: 1fr; gap: 30px; }
    .timeline-line { display: none; }
    .trust-grid { grid-template-columns: 1fr; }
    .contact-grid { grid-template-columns: 1fr; gap: 40px; }
    .section { padding: 72px 0; }
    .section-head { align-items: flex-start; }
    .section-head .meta { text-align: left; }
    .hero-stats { gap: 16px; }
  }

  @media (prefers-reduced-motion: reduce) {
    .route-path { animation: none; }
    .btn:hover { transform: none; }
  }
</style>
