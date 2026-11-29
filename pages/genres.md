---
title: Genres
layout: default
permalink: /genres.html
---

<script>
document.addEventListener("DOMContentLoaded", function () {
  document.body.classList.add("bsb-genres-body");

  const selectors = [
    "#header",
    "header#header",
    ".site-header",
    "nav.navbar",
    ".navbar"
  ];

  selectors.forEach(function (selector) {
    document.querySelectorAll(selector).forEach(function (element) {
      if (!element.classList.contains("bsb-search-nav")) {
        element.style.display = "none";
      }
    });
  });
});
</script>

<style>
  body.bsb-genres-body {
    margin-top: 0 !important;
    padding-top: 0 !important;
    background: #ffffff;
  }

  .bsb-genres-page {
    --bsb-black: #1c1917;
    --bsb-green: #a4ae96;
    --bsb-purple: #c3abba;
    --bsb-off-white: #faf9f6;
    --bsb-gold: #d4af37;
    --bsb-blue: #80a19e;

    width: 100vw;
    max-width: none;
    margin-left: calc(50% - 50vw);
    margin-right: calc(50% - 50vw);
    overflow-x: hidden;
    background: #ffffff;
    color: var(--bsb-black);
    font-family: "Figtree", Arial, sans-serif;
  }

  .bsb-genres-page *,
  .bsb-genres-page *::before,
  .bsb-genres-page *::after {
    box-sizing: border-box;
  }

  /* -----------------------------------------
     INTRO
     ----------------------------------------- */

  .bsb-genres-intro {
    position: relative;
    overflow: hidden;
    padding: 92px 32px 68px;
    background: linear-gradient(135deg, #faf9f6 0%, #eef4f3 52%, #f6f0f4 100%);
  }

  .bsb-genres-intro-inner {
    width: min(1180px, 100%);
    margin: 0 auto;
  }

  .bsb-genres-kicker {
    margin: 0 0 16px;
    color: #6e7568;
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 0.16em;
    text-transform: uppercase;
  }

  .bsb-genres-intro h1 {
    margin: 0 0 20px;
    color: var(--bsb-black);
    font-family: "DM Sans", Arial, sans-serif;
    font-size: clamp(44px, 5vw, 68px);
    font-weight: 600;
    line-height: 1.05;
  }

  .bsb-genres-intro p {
    max-width: 720px;
    margin: 0;
    color: #514d49;
    font-size: clamp(20px, 1.6vw, 24px);
    line-height: 1.5;
  }

  .bsb-genres-intro-rule {
    width: 108px;
    height: 3px;
    margin: 30px 0 0;
    border: 0;
    background: var(--bsb-gold);
  }

  /* -----------------------------------------
     GRID
     ----------------------------------------- */

  .bsb-genres-section {
    padding: 72px 32px 96px;
    background: #ffffff;
  }

  .bsb-genres-grid {
    width: min(1180px, 100%);
    margin: 0 auto;
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 22px;
  }

  .bsb-genre-card {
    --card-accent: var(--bsb-green);
    --card-tint: #f1f3ef;

    position: relative;
    display: flex;
    min-height: 188px;
    padding: 26px 24px 24px;
    overflow: hidden;

    border: 1px solid rgba(28, 25, 23, 0.10);
    background: var(--card-tint);

    color: var(--bsb-black) !important;
    text-decoration: none !important;

    transition:
      transform 0.18s ease,
      box-shadow 0.18s ease,
      border-color 0.18s ease;
  }

  .bsb-genre-card:nth-child(4n + 1) {
    --card-accent: #80a19e;
    --card-tint: #eef4f3;
  }

  .bsb-genre-card:nth-child(4n + 2) {
    --card-accent: #a4ae96;
    --card-tint: #f1f3ef;
  }

  .bsb-genre-card:nth-child(4n + 3) {
    --card-accent: #c3abba;
    --card-tint: #f6f0f4;
  }

  .bsb-genre-card:nth-child(4n) {
    --card-accent: #d4af37;
    --card-tint: #faf6e9;
  }

  .bsb-genre-card::before {
    content: "";
    position: absolute;
    inset: 0 auto 0 0;
    width: 5px;
    background: var(--card-accent);
    transition: width 0.18s ease;
  }

  .bsb-genre-card:hover,
  .bsb-genre-card:focus-visible {
    transform: translateY(-5px);
    border-color: var(--card-accent);
    box-shadow: 0 16px 30px rgba(28, 25, 23, 0.10);
    outline: none;
  }

  .bsb-genre-card:hover::before,
  .bsb-genre-card:focus-visible::before {
    width: 9px;
  }

  .bsb-genre-card-inner {
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
  }

  .bsb-genre-icon {
    width: 52px;
    height: 52px;
    margin-bottom: 24px;
    display: inline-flex;
    align-items: center;
    justify-content: center;

    border: 1px solid color-mix(in srgb, var(--card-accent) 65%, #1c1917 35%);
    background: rgba(255, 255, 255, 0.68);
    color: var(--bsb-black);

    transition:
      background-color 0.18s ease,
      color 0.18s ease,
      transform 0.18s ease;
  }

  .bsb-genre-card:hover .bsb-genre-icon,
  .bsb-genre-card:focus-visible .bsb-genre-icon {
    background: var(--card-accent);
    transform: translateY(-2px);
  }

  .bsb-genre-icon svg {
    width: 28px;
    height: 28px;
    fill: none;
    stroke: currentColor;
    stroke-width: 1.65;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  .bsb-genre-label {
    margin: auto 0 8px;
    color: #6b665f;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }

  .bsb-genre-title-row {
    width: 100%;
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 14px;
  }

  .bsb-genre-title {
    margin: 0;
    color: var(--bsb-black);
    font-family: "DM Sans", Arial, sans-serif;
    font-size: 22px;
    font-weight: 600;
    line-height: 1.25;
  }

  .bsb-genre-arrow {
    flex: 0 0 auto;
    margin-bottom: 2px;
    color: var(--bsb-black);
    font-size: 24px;
    line-height: 1;
    transform: translateX(0);
    transition: transform 0.18s ease;
  }

  .bsb-genre-card:hover .bsb-genre-arrow,
  .bsb-genre-card:focus-visible .bsb-genre-arrow {
    transform: translateX(5px);
  }

  .bsb-genres-note {
    width: min(1180px, 100%);
    margin: 42px auto 0;
    padding-top: 24px;
    border-top: 1px solid rgba(28, 25, 23, 0.14);

    color: #6b665f;
    font-size: 15px;
    line-height: 1.6;
  }

  @media (max-width: 1024px) {
    .bsb-genres-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (max-width: 700px) {
    .bsb-genres-intro {
      padding: 64px 22px 50px;
    }

    .bsb-genres-section {
      padding: 48px 22px 72px;
    }

    .bsb-genres-grid {
      grid-template-columns: 1fr;
      gap: 16px;
    }

    .bsb-genre-card {
      min-height: 160px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .bsb-genre-card,
    .bsb-genre-card::before,
    .bsb-genre-icon,
    .bsb-genre-arrow {
      transition: none;
    }

    .bsb-genre-card:hover,
    .bsb-genre-card:focus-visible {
      transform: none;
    }
  }
</style>

<div class="bsb-genres-page">

  <!-- =========================================
       SHARED NAVIGATION
       ========================================= -->

  <nav class="bsb-search-nav" aria-label="Sisterhood navigation">
    <div class="bsb-search-nav-inner">

      <a href="{{ '/' | relative_url }}">Home</a>

      <div class="bsb-search-nav-dropdown">
        <a href="{{ '/search.html' | relative_url }}">
          Search the Sisterhood
          <span class="bsb-nav-arrow" aria-hidden="true">⌄</span>
        </a>

        <div class="bsb-search-nav-menu">
          <a href="{{ '/genres.html' | relative_url }}" aria-current="page">Genres</a>
          <a href="{{ '/subjects.html' | relative_url }}">Keywords</a>
          <a href="{{ '/locations.html' | relative_url }}">States</a>
          <a href="{{ '/authors/' | relative_url }}">Authors</a>
        </div>
      </div>

      <a href="{{ '/study.html' | relative_url }}">Study the Sisterhood</a>
      <a href="{{ '/teach.html' | relative_url }}">Teach the Sisterhood</a>
      <a href="{{ '/join.html' | relative_url }}">Join the Sisterhood</a>

    </div>
  </nav>

  <!-- =========================================
       INTRO
       ========================================= -->

  <section class="bsb-genres-intro">
    <div class="bsb-genres-intro-inner">
      <p class="bsb-genres-kicker">Search the Sisterhood</p>
      <h1>Genres</h1>
      <p>
        Select a genre to explore works represented in the Sisterhood collection.
      </p>
      <hr class="bsb-genres-intro-rule">
    </div>
  </section>

  <!-- =========================================
       GENRE CARDS
       ========================================= -->

  <section class="bsb-genres-section" aria-label="Browse genres">
    <div class="bsb-genres-grid">

      <a class="bsb-genre-card" href="{{ '/genre/advice-literature/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M5 4.5h10a3 3 0 0 1 3 3V19H8a3 3 0 0 0-3 3V4.5Z"/><path d="M8 19h11V7.5"/><path d="M8 8h6M8 11h7"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Advice Literature</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/biography/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="3.2"/><path d="M5.5 20c.6-4 2.8-6 6.5-6s5.9 2 6.5 6"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Biography</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/cookbook/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M7 3v7M4.5 3v4.5A2.5 2.5 0 0 0 7 10h0a2.5 2.5 0 0 0 2.5-2.5V3M7 10v11"/><path d="M15.5 3c2 2 2.5 5.5 0 8v10"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Cookbook</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/drama/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M4 5.5c3-1 5.5-.8 8 .5v6c0 3.5-2 6-4 7-2-1-4-3.5-4-7v-6.5Z"/><path d="M12 6c2.4-1.1 5-.9 8 .2v6c0 3.5-2 6-4 7-1.5-.7-2.8-2.2-3.5-4"/><path d="M6.4 9h.1M9.5 9h.1M6.5 14c1 .8 2 .8 3 0"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Drama</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/essays/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M5 20c4-7 8-12 14-16"/><path d="M8 16c3 .5 6-1 8-4"/><path d="M11 11c2 .2 4-.6 5.5-2.5"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Essays</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/history/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="8"/><path d="M12 7v5l3.5 2"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">History</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/manuscript/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M7 4h10v16H7z"/><path d="M9.5 8h5M9.5 11h5M9.5 14h3.5"/><path d="M5 6h2M17 18h2"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Manuscript</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/memoir/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M5 5.5h6a3 3 0 0 1 3 3V20a3 3 0 0 0-3-3H5V5.5Z"/><path d="M19 5.5h-5v14.5a3 3 0 0 1 3-3h2V5.5Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Memoir</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/music/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M9 18V6l9-2v12"/><circle cx="6.5" cy="18" r="2.5"/><circle cx="15.5" cy="16" r="2.5"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Music</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/novel/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M4.5 5h6A3.5 3.5 0 0 1 14 8.5V20a3.5 3.5 0 0 0-3.5-3.5h-6V5Z"/><path d="M19.5 5h-2A3.5 3.5 0 0 0 14 8.5V20a3.5 3.5 0 0 1 3.5-3.5h2V5Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Novel</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/pamphlet/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M6 4h9l3 3v13H6z"/><path d="M15 4v4h4M9 11h6M9 14h6"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Pamphlet</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/periodical/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M4 5h13v14H4z"/><path d="M7 8h7M7 11h7M7 14h3"/><path d="M17 8h3v9a2 2 0 0 1-2 2h-1"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Periodical</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/poetry/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M5 20c5-8 9-12 14-16"/><path d="M9 16c1.5.5 3.3.1 5-1.2"/><path d="M12 11c1.5.2 3-.5 4.2-1.7"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Poetry</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/reference/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><circle cx="10.5" cy="10.5" r="5.5"/><path d="m14.5 14.5 5 5"/><path d="M8.5 9h4M8.5 12h3"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Reference</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/religious-instruction/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M5 6h6a3 3 0 0 1 3 3v10a3 3 0 0 0-3-3H5V6Z"/><path d="M19 6h-2a3 3 0 0 0-3 3v10a3 3 0 0 1 3-3h2V6Z"/><path d="M12 3v3M10.5 4.5h3"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Religious Instruction</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/report/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M6 4h12v16H6z"/><path d="M9 15v-3M12 15V9M15 15v-5M9 7h6"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Report</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/scholarly-work/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="m3 9 9-5 9 5-9 5-9-5Z"/><path d="M7 12v4c2.8 2 7.2 2 10 0v-4M21 9v6"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Scholarly Work</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/stories/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M5 5.5h6a3 3 0 0 1 3 3V20a3 3 0 0 0-3-3H5V5.5Z"/><path d="M19 5.5h-5v14.5a3 3 0 0 1 3-3h2V5.5Z"/><path d="m18.5 3 .5 1.2 1.2.5-1.2.5-.5 1.2-.5-1.2-1.2-.5 1.2-.5.5-1.2Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Stories</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/textbook/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M6 5h12v4H6zM5 10h12v4H5zM7 15h12v4H7z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Textbook</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card" href="{{ '/genre/travel-narrative/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="8"/><path d="m15.5 8.5-2 5-5 2 2-5 5-2Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Travel Narrative</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

    </div>

    <p class="bsb-genres-note">
      Browse by genre to move from the collection as a whole into more focused groups of works.
    </p>
  </section>

</div>

{% include bsb-footer.html %}
