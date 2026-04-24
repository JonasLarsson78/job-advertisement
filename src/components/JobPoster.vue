<script setup>
const about =
  'Hej! Jag heter Jonas — en frontend-fokuserad systemutvecklare med 5+ års yrkeserfarenhet av att bygga moderna, skalbara och användarvänliga webbapplikationer. Specialiserad på Vue 3, TypeScript, JavaScript och Node.js med praktisk erfarenhet av React, AWS-pipelines, MySQL och API-integrationer. Under mina år på Zmarta byggde jag kundflöden inom finans och jämförelsetjänster — med fokus på prestanda, tillgänglighet, UX och robust kodkvalitet. Jag brinner för att lösa verkliga problem och skapa enkla lösningar för komplexa flöden.'

const skills = {
  Frontend: ['HTML', 'CSS', 'SASS', 'JavaScript', 'TypeScript', 'Vue 3', 'Pinia', 'Vuex', 'React', 'Svelte', 'Vite', 'Bootstrap'],
  Backend: ['Node.js', 'Express', 'GraphQL', 'Go'],
  'AI · Verktyg · DevOps': ['Claude AI', 'Docker', 'npm', 'GitHub', 'Postman', 'Vercel', 'Webpack', 'GitHub Actions', 'AWS'],
  'Design & UX': ['Figma'],
  Databaser: ['MySQL', 'MongoDB', 'SQLite'],
  Testing: ['Jest', 'Vitest'],
  'Auth & Säkerhet': ['OAuth2', 'JWT'],
}

const experience = [
  {
    role: 'Systemutvecklare',
    company: 'Zmarta AB · Ängelholm',
    period: 'Aug 2020 – Aug 2025',
    highlights: [
      'Vue 3 + TypeScript — kundflöden, formulär, dashboards & interna verktyg',
      'Node.js backend-tjänster & integration av interna och externa API:er',
      'AWS CI/CD-pipelines och automatiserade distributionsflöden',
      'MySQL, GraphQL & tätt samarbete med design via Figma och designsystem',
      '+30–50% förbättrad sidprestanda via cachning, lazy loading & kodoptimering',
    ],
  },
  {
    role: 'Frontend-utvecklare · LIA 2',
    company: 'Sogeti · Helsingborg',
    period: 'Mar 2020 – Maj 2020',
    highlights: null,
  },
  {
    role: 'Frontend-utvecklare · LIA 1',
    company: 'Sogeti · Helsingborg',
    period: 'Sep 2019 – Dec 2019',
    highlights: null,
  },
]

const references = [
  {
    name: 'Jesper Ekberg',
    company: 'Zmarta AB',
    email: 'jesper.ekberg@mephistopheles.se',
    phone: '0703-394666',
  },
  {
    name: 'Christoffer Lönnerfors',
    company: 'Zmarta AB',
    email: 'christoffer.lonnerfors@gmail.com',
    phone: '0703-586538',
  },
]
</script>

<template>
  <div class="paper">

    <!-- ─── Top strips ─────────────────────────────────────────────── -->
    <div class="topstrips">
      <div class="strip">
        <span class="strip__dot" />
        TILLGÄNGLIG FÖR UPPDRAG
      </div>
      <div class="strip strip--right">
        VUE&thinsp;3 &nbsp;·&nbsp; TYPESCRIPT &nbsp;·&nbsp; NODE.JS
      </div>
    </div>

    <!-- ─── Teasers ────────────────────────────────────────────────── -->
    <div class="teasers">
      <article class="teaser teaser--red">
        <div class="teaser__pixelbar teaser__pixelbar--red" aria-hidden="true" />
        <p class="teaser__label">■ Erfarenhet</p>
        <h3 class="teaser__head"><em>5+ års erfarenhet av finanstech</em></h3>
        <p class="teaser__text">Systemutvecklare med gedigen yrkeserfarenhet från ett av Sveriges ledande jämförelseföretag.</p>
        <span class="teaser__ref">▶ ERFARENHET, SID 2</span>
      </article>
      <article class="teaser teaser--yellow">
        <div class="teaser__pixelbar teaser__pixelbar--yellow" aria-hidden="true" />
        <p class="teaser__label">■ Kompetenser</p>
        <h3 class="teaser__head"><em>Frontend-specialist söker nästa utmaning</em></h3>
        <p class="teaser__text">Specialiserad på Vue 3, TypeScript och moderna frontend-arkitekturer med fullt AWS-ekosystem.</p>
        <span class="teaser__ref">▶ KOMPETENSER, SID 3</span>
      </article>
    </div>

    <!-- ─── Masthead ───────────────────────────────────────────────── -->
    <header class="masthead">
      <div class="masthead__pixel-top" aria-hidden="true">
        <span v-for="i in 40" :key="i" class="masthead__pixel-block" />
      </div>
      <p class="masthead__meta">// SYSTEMUTVECKLARE &ensp;·&ensp; GRUNDAD 1978 &ensp;·&ensp; HELSINGBORG</p>
      <div class="masthead__rule" />
      <h1 class="masthead__name">JONAS LARSSON</h1>
      <div class="masthead__rule masthead__rule--thin" />
      <div class="masthead__subbar">
        <span class="masthead__subbar-badge">▶ SÖKER JOBB</span>
        <span class="masthead__subbar-items">
          <span>Systemutvecklare</span>
          <span class="masthead__sep">◆</span>
          <span>Tillgänglig omgående</span>
          <span class="masthead__sep">◆</span>
          <span>jl.7804@gmail.com &ensp;·&ensp; 0706-444922</span>
        </span>
      </div>
    </header>

    <!-- ─── Body layout ────────────────────────────────────────────── -->
    <div class="layout">

      <!-- Sidebar -->
      <aside class="sidebar">

        <!-- Portrait with pixel photo -->
        <div class="portrait">
          <img
            src="/jonas_pixel.png"
            alt="Jonas Larsson"
            class="portrait__img"
          />
          <div class="portrait__caption">
            <span class="portrait__name">JONAS LARSSON</span>
            <span class="portrait__sub">// SYSTEMUTVECKLARE</span>
          </div>
        </div>

        <section class="sb-section">
          <h4 class="sb-section__label">▸ KONTAKT</h4>
          <dl class="clist">
            <div class="clist__row">
              <dt>ADR</dt>
              <dd>Engelska gången 29C<br />254 51 Helsingborg</dd>
            </div>
            <div class="clist__row">
              <dt>TEL</dt>
              <dd><a href="tel:0706444922">0706-444922</a></dd>
            </div>
            <div class="clist__row">
              <dt>MAIL</dt>
              <dd><a href="mailto:jl.7804@gmail.com">jl.7804@gmail.com</a></dd>
            </div>
            <div class="clist__row">
              <dt>LI</dt>
              <dd>
                <a href="https://www.linkedin.com/in/jonlarsson/" target="_blank" rel="noopener">
                  linkedin.com/in/jonlarsson
                </a>
              </dd>
            </div>
            <div class="clist__row">
              <dt>GH</dt>
              <dd>
                <a href="https://github.com/JonasLarsson78" target="_blank" rel="noopener">
                  JonasLarsson78
                </a>
              </dd>
            </div>
          </dl>
        </section>

        <section class="sb-section">
          <h4 class="sb-section__label">▸ REFERENSER</h4>
          <div class="reflist">
            <div v-for="ref in references" :key="ref.name" class="refitem">
              <strong class="refitem__name">{{ ref.name }}</strong>
              <span class="refitem__co">{{ ref.company }}</span>
              <a :href="`mailto:${ref.email}`">{{ ref.email }}</a>
              <a :href="`tel:${ref.phone.replace(/-/g, '')}`">{{ ref.phone }}</a>
            </div>
          </div>
        </section>

      </aside>

      <!-- Main article column -->
      <main class="main-col">

        <!-- Big headline -->
        <div class="story-head">
          <div class="story-head__kicker">// JONAS LARSSON, 46, SYSTEMUTVECKLARE:</div>
          <h2 class="story-head__display">
            SÖKER <span class="story-head__accent">JOBB</span>
          </h2>
          <p class="story-head__deck">
            Frontendutvecklare med 5+ år i branschen söker nästa utmaning
            — <em>Vue 3, TypeScript och en plats där kod gör skillnad.</em>
          </p>
        </div>

        <div class="divider" />

        <!-- About -->
        <div class="article-text">
          <p>{{ about }}</p>
        </div>

        <div class="divider" />

        <!-- Skills -->
        <section>
          <h3 class="section-flag">▸ KOMPETENSER</h3>
          <div class="skill-rows">
            <div v-for="(items, cat) in skills" :key="cat" class="skill-row">
              <span class="skill-row__cat">{{ cat }}:</span>
              <span class="skill-row__list">{{ items.join(' · ') }}</span>
            </div>
          </div>
        </section>

        <div class="divider" />

        <!-- Experience -->
        <section>
          <h3 class="section-flag">▸ ERFARENHET</h3>
          <div class="explist">
            <div v-for="(job, i) in experience" :key="i" class="expitem">
              <div class="expitem__head">
                <strong>{{ job.role }}</strong>
                <time class="expitem__period">{{ job.period }}</time>
              </div>
              <p class="expitem__company">{{ job.company }}</p>
              <ul v-if="job.highlights" class="expitem__list">
                <li v-for="h in job.highlights" :key="h">{{ h }}</li>
              </ul>
            </div>
          </div>
        </section>

      </main>
    </div>

    <!-- ─── Footer ────────────────────────────────────────────────── -->
    <footer class="paperfooter">
      <span class="paperfooter__name">JONAS LARSSON</span>
      <span class="paperfooter__divider" />
      <div class="paperfooter__links">
        <a href="tel:0706444922">0706-444922</a>
        <a href="mailto:jl.7804@gmail.com">jl.7804@gmail.com</a>
        <a href="https://www.linkedin.com/in/jonlarsson/" target="_blank" rel="noopener">linkedin.com/in/jonlarsson</a>
        <a href="https://github.com/JonasLarsson78" target="_blank" rel="noopener">github.com/JonasLarsson78</a>
      </div>
    </footer>

  </div>
</template>

<style lang="scss">
// ─── Tokens ───────────────────────────────────────────────────────────────────
$ink:    #0d0b08;         // very dark — for truly dark surfaces
$fg:     #e2d8bc;         // primary text / light borders
$paper:  #1d1a14;         // dark warm paper
$paper2: #161310;         // sidebar / darker surface
$border: #3e3828;         // structural borders on dark
$yellow: #ffd700;
$amber:  #cc8800;
$red:    #ff3344;
$blue:   #7799ee;
$muted:  #8a7e66;
$pixel:  'Press Start 2P', monospace;
$display:'Anton', Impact, 'Arial Narrow', sans-serif;
$head:   'Oswald', 'Arial Narrow', sans-serif;
$body:   'Roboto', Arial, sans-serif;

// Pixel shadow mixin
@mixin px-shadow($color: $border, $d: 4px) {
  box-shadow: $d $d 0 $color;
}

// ─── Paper wrapper ────────────────────────────────────────────────────────────
.paper {
  max-width: 1060px;
  margin: 0 auto;
  background: $paper;
  border: 3px solid $yellow;
  box-shadow: 8px 8px 0 rgba($yellow, 0.28);
  image-rendering: pixelated;
  image-rendering: crisp-edges;
}

// ─── Top strips ───────────────────────────────────────────────────────────────
.topstrips {
  display: flex;
  border-bottom: 3px solid $border;
}

.strip {
  background: $yellow;
  color: $ink;
  font-family: $pixel;
  font-size: 9px;
  letter-spacing: 0.04em;
  padding: 10px 18px;
  display: flex;
  align-items: center;
  gap: 10px;
  flex: 1;
  overflow: hidden;

  &:first-child {
    border-right: 3px solid rgba($ink, 0.3);
  }

  &--right {
    justify-content: flex-end;
    font-size: 8px;
  }

  &__dot {
    display: block;
    width: 8px;
    height: 8px;
    background: $red;
    flex-shrink: 0;
    box-shadow: 0 0 0 2px rgba($ink, 0.4);
    animation: dot-blink 1.6s step-end infinite;
  }
}

// ─── Teasers ──────────────────────────────────────────────────────────────────
.teasers {
  display: grid;
  grid-template-columns: 1fr 1fr;
  border-bottom: 3px solid $border;
}

.teaser {
  padding: 0;
  display: flex;
  flex-direction: column;

  &--yellow {
    border-left: 3px solid $border;
  }

  &__pixelbar {
    height: 6px;
    background-image: repeating-linear-gradient(
      90deg,
      transparent 0px,
      transparent 6px,
      rgba(0,0,0,0.25) 6px,
      rgba(0,0,0,0.25) 8px
    );

    &--red    { background-color: $red; }
    &--yellow { background-color: $amber; }
  }

  &__label {
    font-family: $pixel;
    font-size: 7px;
    color: $muted;
    padding: 10px 16px 4px;
    letter-spacing: 0.06em;
  }

  &__head {
    font-family: Georgia, serif;
    font-size: 15px;
    font-weight: 700;
    font-style: italic;
    line-height: 1.3;
    color: $fg;
    padding: 2px 16px 6px;
  }

  &__text {
    font-family: $body;
    font-size: 12.5px;
    line-height: 1.55;
    color: rgba($fg, 0.65);
    padding: 0 16px;
    flex: 1;
  }

  &__ref {
    font-family: $pixel;
    font-size: 7px;
    color: $muted;
    padding: 8px 16px 12px;
    letter-spacing: 0.04em;
  }
}

// ─── Masthead ─────────────────────────────────────────────────────────────────
.masthead {
  text-align: center;
  background: #110f0a;
  border-bottom: 3px solid $border;

  &__pixel-top {
    display: flex;
    height: 10px;
    overflow: hidden;
  }

  &__pixel-block {
    flex: 1;
    height: 100%;

    &:nth-child(odd)  { background: $yellow; }
    &:nth-child(even) { background: $ink; }
  }

  &__meta {
    font-family: $pixel;
    font-size: 7px;
    color: $muted;
    letter-spacing: 0.04em;
    padding: 10px 20px 8px;
  }

  &__rule {
    height: 4px;
    background: $border;
    margin: 0 20px;

    &--thin {
      height: 2px;
      background: rgba($fg, 0.08);
      margin-top: 4px;
    }
  }

  &__name {
    font-family: $display;
    font-size: clamp(52px, 9vw, 112px);
    line-height: 1;
    letter-spacing: -0.01em;
    color: $fg;
    padding: 6px 20px 8px;
    text-transform: uppercase;
    text-shadow:
      3px 3px 0 rgba($yellow, 0.35),
      5px 5px 0 rgba(0, 0, 0, 0.4);
  }

  &__subbar {
    display: flex;
    align-items: stretch;
    min-height: 38px;
    border-top: 3px solid $border;
  }

  &__subbar-badge {
    display: flex;
    align-items: center;
    padding: 10px 18px;
    background: $yellow;
    font-family: $pixel;
    font-size: 9px;
    letter-spacing: 0.06em;
    color: $ink;
    white-space: nowrap;
    border-right: 3px solid $border;
  }

  &__subbar-items {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 0 12px;
    padding: 8px 20px;
    background: $ink;
    flex: 1;
    justify-content: center;
    font-family: $pixel;
    font-size: 7px;
    letter-spacing: 0.06em;
    color: rgba($fg, 0.65);
  }

  &__sep {
    font-size: 6px;
    opacity: 0.3;
  }
}

// ─── Body layout ──────────────────────────────────────────────────────────────
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;

  @media (max-width: 760px) {
    grid-template-columns: 1fr;
  }
}

// ─── Sidebar ──────────────────────────────────────────────────────────────────
.sidebar {
  background: $paper2;
  border-right: 3px solid $border;
  display: flex;
  flex-direction: column;

  @media (max-width: 760px) {
    border-right: none;
    border-top: 3px solid $border;
    order: 2;
  }
}

// ─── Portrait ─────────────────────────────────────────────────────────────────
.portrait {
  border-bottom: 3px solid $yellow;
  background: $ink;
  overflow: hidden;

  &__img {
    width: 100%;
    display: block;
    image-rendering: pixelated;
    image-rendering: crisp-edges;
    filter: contrast(1.05) saturate(1.1);
  }

  &__caption {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5px;
    padding: 10px 12px;
    background: $ink;
  }

  &__name {
    font-family: $pixel;
    font-size: 8px;
    color: $yellow;
    letter-spacing: 0.04em;
  }

  &__sub {
    font-family: $pixel;
    font-size: 6px;
    color: $muted;
    letter-spacing: 0.06em;
  }
}

// ─── Sidebar sections ─────────────────────────────────────────────────────────
.sb-section {
  padding: 14px 14px 12px;
  border-bottom: 1px solid rgba($fg, 0.08);

  &__label {
    font-family: $pixel;
    font-size: 8px;
    letter-spacing: 0.08em;
    color: $fg;
    border-bottom: 2px solid $border;
    padding-bottom: 6px;
    margin-bottom: 12px;
  }
}

.clist {
  display: flex;
  flex-direction: column;
  gap: 9px;

  &__row {
    display: grid;
    grid-template-columns: 36px 1fr;
    gap: 6px;
    align-items: start;

    dt {
      font-family: $pixel;
      font-size: 6px;
      color: $muted;
      font-weight: 400;
      padding-top: 2px;
      letter-spacing: 0.04em;
    }

    dd {
      font-family: $body;
      font-size: 12px;
      color: $fg;
      line-height: 1.45;

      a {
        color: $blue;
        text-decoration: none;
        word-break: break-word;

        &:hover { text-decoration: underline; }
      }
    }
  }
}

.reflist {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.refitem {
  display: flex;
  flex-direction: column;
  gap: 2px;
  background: rgba($fg, 0.04);
  border: 2px solid rgba($fg, 0.1);
  padding: 9px 10px;
  font-family: $body;
  font-size: 12px;
  @include px-shadow(rgba($fg, 0.08), 3px);

  &__name {
    font-family: $pixel;
    font-size: 7px;
    color: $fg;
    letter-spacing: 0.04em;
    margin-bottom: 2px;
  }

  &__co {
    color: $muted;
    font-size: 11px;
    margin-bottom: 4px;
  }

  a {
    color: $blue;
    text-decoration: none;
    word-break: break-all;
    font-size: 11.5px;

    &:hover { text-decoration: underline; }
  }
}

// ─── Main column ──────────────────────────────────────────────────────────────
.main-col {
  padding: 24px 28px 32px;

  @media (max-width: 760px) {
    order: 1;
    padding: 18px 16px 24px;
  }
}

// ─── Story headline ───────────────────────────────────────────────────────────
.story-head {
  padding-bottom: 20px;

  &__kicker {
    font-family: $pixel;
    font-size: 8px;
    color: $red;
    margin-bottom: 10px;
    letter-spacing: 0.04em;
  }

  &__display {
    font-family: $display;
    font-size: clamp(48px, 8.5vw, 112px);
    line-height: 1;
    letter-spacing: -0.01em;
    text-transform: uppercase;
    color: $fg;
    margin-bottom: 18px;
    margin-top: 18px;
    white-space: nowrap;
    text-shadow: 4px 4px 0 rgba(0, 0, 0, 0.5);

  }

  &__accent {
    color: $red;
    text-shadow: 4px 4px 0 rgba($red, 0.3);
  }

  &__deck {
    font-family: Georgia, serif;
    font-size: 16px;
    line-height: 1.55;
    color: rgba($fg, 0.85);
    border-left: 5px solid $yellow;
    padding-left: 14px;
    max-width: 520px;
  }
}

// ─── Divider ──────────────────────────────────────────────────────────────────
.divider {
  height: 2px;
  background: repeating-linear-gradient(
    90deg,
    $ink 0px,
    $ink 8px,
    transparent 8px,
    transparent 12px
  );
  margin: 22px 0;
  opacity: 0.25;
}

// ─── Article text ─────────────────────────────────────────────────────────────
.article-text {
  p {
    font-family: $body;
    font-size: 14px;
    line-height: 1.75;
    color: rgba($fg, 0.82);
    column-count: 2;
    column-gap: 28px;
    column-rule: 1px solid rgba($fg, 0.08);

    @media (max-width: 560px) {
      column-count: 1;
    }
  }
}

// ─── Section flag ─────────────────────────────────────────────────────────────
.section-flag {
  display: inline-block;
  font-family: $pixel;
  font-size: 8px;
  letter-spacing: 0.08em;
  background: $yellow;
  color: $ink;
  padding: 6px 14px;
  margin-bottom: 16px;
  border: 2px solid $yellow;
  @include px-shadow($yellow, 4px);
}

// ─── Skills ───────────────────────────────────────────────────────────────────
.skill-rows {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.skill-row {
  font-family: $body;
  font-size: 13.5px;
  line-height: 1.6;

  &__cat {
    font-family: $pixel;
    font-size: 7px;
    font-weight: 400;
    letter-spacing: 0.06em;
    margin-right: 6px;
    color: $fg;
    vertical-align: middle;
  }

  &__list {
    color: $muted;
  }
}

// ─── Experience ───────────────────────────────────────────────────────────────
.explist {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.expitem {
  padding-left: 16px;
  border-left: 4px solid $yellow;

  &__head {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 6px;
    margin-bottom: 3px;

    strong {
      font-family: $head;
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: $fg;
    }
  }

  &__period {
    font-family: $pixel;
    font-size: 7px;
    color: $muted;
    flex-shrink: 0;
    letter-spacing: 0.04em;
  }

  &__company {
    font-family: $body;
    font-size: 13px;
    font-style: italic;
    color: $muted;
    margin-bottom: 9px;
  }

  &__list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 5px;

    li {
      font-family: $body;
      font-size: 13px;
      color: rgba($fg, 0.78);
      line-height: 1.5;
      padding-left: 16px;
      position: relative;

      &::before {
        content: '▸';
        position: absolute;
        left: 0;
        color: $red;
        font-size: 10px;
        top: 2px;
      }
    }
  }
}

// ─── Footer ───────────────────────────────────────────────────────────────────
.paperfooter {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px 0;
  background: $ink;
  padding: 12px 20px;
  border-top: 3px solid $yellow;

  &__name {
    font-family: $pixel;
    font-size: 9px;
    letter-spacing: 0.08em;
    color: $yellow;
    flex-shrink: 0;
    text-shadow: 2px 2px 0 rgba($yellow, 0.25);
  }

  &__divider {
    width: 2px;
    height: 16px;
    background: rgba($fg, 0.15);
    margin: 0 16px;
    flex-shrink: 0;
  }

  &__links {
    display: flex;
    flex-wrap: wrap;
    gap: 4px 18px;
    font-family: $body;
    font-size: 12px;

    a {
      color: $muted;
      text-decoration: none;
      transition: color 0.1s;

      &:hover { color: $yellow; }
    }
  }
}

// ─── Animations ───────────────────────────────────────────────────────────────
@keyframes dot-blink {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0; }
}
</style>
