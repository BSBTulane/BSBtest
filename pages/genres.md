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
    width: 100%;
    min-height: 468px;
    padding: 78px 24px;

    display: flex;
    align-items: center;
    justify-content: center;

    background:
      url("{{ '/assets/img/bsb/Copy-of-This-Beautiful-Sisterhood-of-Books-6.png' | relative_url }}")
      center center / cover no-repeat;
  }

  .bsb-genres-intro-inner {
    width: min(1268px, 100%);
    margin: 0 auto;
    padding: 54px 18px 50px;

    background: rgba(128, 161, 158, 0.58);
  }

  .bsb-genres-intro h1 {
    margin: 0 0 46px;
    color: #1c1917;

    font-family: "DM Sans", Arial, sans-serif;
    font-size: clamp(44px, 4vw, 58px);
    font-weight: 400;
    line-height: 1.08;
  }

  .bsb-genres-intro p {
    margin: 0;
    color: #1c1917;

    font-family: "Figtree", Arial, sans-serif;
    font-size: clamp(19px, 1.55vw, 24px);
    font-weight: 400;
    line-height: 1.45;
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
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 28px;
    align-items: stretch;
  }

  .bsb-genre-card {
    --card-bg: #9ec4c0;
    --card-hover: #86aaa6;

    position: relative;
    display: flex;
    align-items: center;
    min-height: 118px;
    padding: 24px;

    background: var(--card-bg);
    border: 0;
    border-radius: 12px;
    box-shadow: none;

    color: #0a0a0a !important;
    text-decoration: none !important;

    transition:
      background-color 0.15s ease,
      transform 0.15s ease,
      box-shadow 0.15s ease;
  }

  .bsb-genre-card:hover,
  .bsb-genre-card:focus-visible {
    background: var(--card-hover);
    transform: translateY(-3px);
    box-shadow: 0 10px 22px rgba(28, 25, 23, 0.10);
    outline: none;
  }


  /*
    Semantic color groups; group names are not displayed to visitors.
  */
  .bsb-genre-card.genre-literary {
    --card-bg: #cbbac9;
    --card-hover: #b3a1b1;
  }

  .bsb-genre-card.genre-scholarly {
    --card-bg: #9ec4c0;
    --card-hover: #86aaa6;
  }

  .bsb-genre-card.genre-instructional {
    --card-bg: #c0c9ad;
    --card-hover: #aab394;
  }

  .bsb-genre-card.genre-format {
    --card-bg: #d7c7b0;
    --card-hover: #c2af94;
  }

  .bsb-genre-card::before {
    content: none !important;
  }

  .bsb-genre-card-inner {
    width: 100%;
    display: grid;
    grid-template-columns: 57px minmax(0, 1fr) auto;
    grid-template-rows: auto auto;
    column-gap: 20px;
    row-gap: 4px;
    align-items: center;
  }

  /*
    Icon treatment intentionally matches the Join-page contributor cards:
    black SVG, compact gold square, rounded corners.
  */
  .bsb-genre-icon {
    box-sizing: content-box;
    grid-column: 1;
    grid-row: 1 / 3;

    width: 25px;
    height: 25px;
    margin: 0;
    padding: 16px;

    display: flex;
    align-items: center;
    justify-content: center;

    color: #0a0a0a;
    background: #d4af37;

    border: 0;
    border-radius: 7px;

    transition: transform 0.15s ease;
  }

  .bsb-genre-card:hover .bsb-genre-icon,
  .bsb-genre-card:focus-visible .bsb-genre-icon {
    transform: scale(1.04);
  }

  .bsb-genre-icon svg {
    width: 25px;
    height: 25px;
    display: block;
    fill: currentColor;
    stroke: none;
  }

  .bsb-genre-label {
    grid-column: 2;
    grid-row: 1;
    align-self: end;

    margin: 0;
    color: #26312f;

    font-size: 12px;
    font-weight: 600;
    line-height: 1.2;
    letter-spacing: 0.10em;
    text-transform: uppercase;
  }

  .bsb-genre-title-row {
    grid-column: 2 / 4;
    grid-row: 2;

    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .bsb-genre-title {
    margin: 0;
    color: #080808;

    font-family: "Figtree", Arial, sans-serif;
    font-size: 20px;
    font-weight: 400;
    line-height: 1.2;
  }

  .bsb-genre-arrow {
    flex: 0 0 auto;
    color: #0a0a0a;
    font-size: 22px;
    line-height: 1;

    transform: translateX(0);
    transition: transform 0.15s ease;
  }

  .bsb-genre-card:hover .bsb-genre-arrow,
  .bsb-genre-card:focus-visible .bsb-genre-arrow {
    transform: translateX(4px);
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
      min-height: 340px;
      padding: 46px 20px;
    }

    .bsb-genres-intro-inner {
      padding: 38px 22px 34px;
    }

    .bsb-genres-intro h1 {
      margin-bottom: 28px;
    }

    .bsb-genres-section {
      padding: 48px 22px 72px;
    }

    .bsb-genres-grid {
      grid-template-columns: 1fr;
      gap: 16px;
    }

    .bsb-genre-card {
      min-height: 108px;
      padding: 20px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .bsb-genre-card,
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
       INTRO
       ========================================= -->

  <section class="bsb-genres-intro">
    <div class="bsb-genres-intro-inner">
      <h1>Genres</h1>
      <p>
        Recovering the 1884 Woman’s Literary Department for the
        21<sup>st</sup> Century
      </p>
    </div>
  </section>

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
       GENRE CARDS
       ========================================= -->

  <section class="bsb-genres-section" aria-label="Browse genres">
    <div class="bsb-genres-grid">

      <a class="bsb-genre-card genre-literary" href="{{ '/genre/drama/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 4.7c3.4-1.2 6.4-.9 9 .8v6.1c0 4-2.2 6.9-4.5 8.1C5.2 18.5 3 15.6 3 11.6V4.7Zm2.8 4.2a1 1 0 1 0 0-2 1 1 0 0 0 0 2Zm3.5 0a1 1 0 1 0 0-2 1 1 0 0 0 0 2ZM6.3 13c.8.9 1.6 1.3 2.5 1.3s1.8-.4 2.4-1.3H6.3Z"/><path d="M12 5.5c2.5-1.4 5.5-1.5 9-.3v6.4c0 4-2.2 6.9-4.5 8.1-1.2-.6-2.4-1.8-3.2-3.3.7-1.4 1.2-3.1 1.2-4.8V7.2c-.8-.7-1.6-1.2-2.5-1.7Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Drama</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-literary" href="{{ '/genre/essays/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 512 512" aria-hidden="true"><path d="M512 0C460.22 3.56 96.44 38.2 71.01 287.61c-3.09 26.66-4.84 53.44-5.99 80.24l178.87-178.69c6.25-6.25 16.4-6.25 22.65 0s6.25 16.38 0 22.63L7.04 471.03c-9.38 9.37-9.38 24.57 0 33.94 9.38 9.37 24.59 9.37 33.98 0l57.13-57.07c42.09-.14 84.15-2.53 125.96-7.36 53.48-5.44 97.02-26.47 132.58-56.54H255.74l146.79-48.88c11.25-14.89 21.37-30.71 30.45-47.12h-81.14l106.54-53.21C500.29 132.86 510.19 26.26 512 0z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Essays</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-literary" href="{{ '/genre/memoir/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 3h13a3 3 0 0 1 3 3v15H7a3 3 0 0 1-3-3V3Zm4 3v2h8V6H8Zm0 4v2h8v-2H8Zm0 4v2h5v-2H8Z"/><path d="M15 3h3v7l-1.5-1-1.5 1V3Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Memoir</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-literary" href="{{ '/genre/novel/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 4.5c3.2-.8 6-.3 8.2 1.5v14.2C9 18.6 6.2 18 3 18.8V4.5Zm18 0c-3.2-.8-6-.3-8.2 1.5v14.2c2.2-1.6 5-2.2 8.2-1.4V4.5Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Novel</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-literary" href="{{ '/genre/poetry/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 512 512" aria-hidden="true"><path d="M512 0C460.22 3.56 96.44 38.2 71.01 287.61c-3.09 26.66-4.84 53.44-5.99 80.24l178.87-178.69c6.25-6.25 16.4-6.25 22.65 0s6.25 16.38 0 22.63L7.04 471.03c-9.38 9.37-9.38 24.57 0 33.94 9.38 9.37 24.59 9.37 33.98 0l57.13-57.07c42.09-.14 84.15-2.53 125.96-7.36 53.48-5.44 97.02-26.47 132.58-56.54H255.74l146.79-48.88c11.25-14.89 21.37-30.71 30.45-47.12h-81.14l106.54-53.21C500.29 132.86 510.19 26.26 512 0z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Poetry</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-literary" href="{{ '/genre/stories/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 4h12a4 4 0 0 1 4 4v9H9l-5 4v-4H3V4Zm4 4v2h8V8H7Zm0 4v2h6v-2H7Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Stories</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-scholarly" href="{{ '/genre/biography/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="7" r="4"/><path d="M4 21c.4-5.3 3.1-8 8-8s7.6 2.7 8 8H4Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Biography</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-scholarly" href="{{ '/genre/history/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 2h12v3c0 3.2-1.6 5.7-4 7 2.4 1.3 4 3.8 4 7v3H6v-3c0-3.2 1.6-5.7 4-7-2.4-1.3-4-3.8-4-7V2Zm3 3c0 2.3 1.1 4 3 5 1.9-1 3-2.7 3-5H9Zm6 14c0-2.3-1.1-4-3-5-1.9 1-3 2.7-3 5h6Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">History</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-scholarly" href="{{ '/genre/reference/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M10.5 3a7.5 7.5 0 1 0 4.7 13.3l4.75 4.75 2.1-2.1-4.75-4.75A7.5 7.5 0 0 0 10.5 3Zm0 3a4.5 4.5 0 1 1 0 9 4.5 4.5 0 0 1 0-9Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Reference</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-scholarly" href="{{ '/genre/report/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 2h16v20H4V2Zm3 14h2v3H7v-3Zm4-5h2v8h-2v-8Zm4-4h2v12h-2V7ZM7 5v2h10V5H7Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Report</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-scholarly" href="{{ '/genre/scholarly-work/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M1.5 8 12 3l10.5 5L12 13 1.5 8Z"/><path d="M5 11.2V16c4.5 3.5 9.5 3.5 14 0v-4.8L12 14.5 5 11.2Z"/><path d="M21 9.5h2V16h-2V9.5Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Scholarly Work</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-scholarly" href="{{ '/genre/textbook/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 3h15v5H4V3Zm2 7h15v5H6v-5ZM3 17h15v4H3v-4Z"/><path d="M7 4h2v3H7V4Zm3 7h2v3h-2v-3Zm-4 7h2v2H6v-2Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Textbook</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-instructional" href="{{ '/genre/advice-literature/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 4.2c3.1-.7 5.8-.3 8 1.3v14.3c-2.2-1.5-4.9-2-8-1.3V4.2Zm18 0c-3.1-.7-5.8-.3-8 1.3v14.3c2.2-1.5 4.9-2 8-1.3V4.2Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Advice Literature</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-instructional" href="{{ '/genre/cookbook/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 3h2v6h1V3h2v6h1V3h2v5.2c0 2.2-1.1 3.6-3 4.2V21H7v-8.6c-2-.6-3-2-3-4.2V3Zm12.5 0c2.8 1.7 3.7 5.7 1.4 9.2V21h-2.2v-7.9c-1.4-.5-2.2-1.8-2.2-3.4 0-2.8 1.2-5.3 3-6.7Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Cookbook</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-instructional" href="{{ '/genre/religious-instruction/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M10 2h4v5h5v4h-5v11h-4V11H5V7h5V2Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Religious Instruction</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-format" href="{{ '/genre/manuscript/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 2h11a3 3 0 0 1 3 3v14H8a4 4 0 0 0-4 3V5a3 3 0 0 1 2-3Zm2 5v2h8V7H8Zm0 4v2h8v-2H8Zm0 4v2h5v-2H8Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Manuscript</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-format" href="{{ '/genre/music/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 4v11.2A4 4 0 1 0 11 19V8.3l7-1.6v6.5A4 4 0 1 0 20 17V3L9 5.5V4Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Music</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-format" href="{{ '/genre/pamphlet/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 2h10l4 4v16H5V2Zm9 1.8V8h4.2L14 3.8ZM8 11v2h8v-2H8Zm0 4v2h8v-2H8Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Pamphlet</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-format" href="{{ '/genre/periodical/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 3h15v16h-2V5H5v14h11v2H3V3Z"/><path d="M7 7h7v5H7V7Zm0 7h3v2H7v-2Zm4 0h3v2h-3v-2Z"/><path d="M18 7h3v12a2 2 0 0 1-2 2h-1V7Z"/></svg>
          </span>
          <span class="bsb-genre-label">Genre</span>
          <span class="bsb-genre-title-row"><span class="bsb-genre-title">Periodical</span><span class="bsb-genre-arrow">→</span></span>
        </div>
      </a>

      <a class="bsb-genre-card genre-format" href="{{ '/genre/travel-narrative/' | relative_url }}">
        <div class="bsb-genre-card-inner">
          <span class="bsb-genre-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a8 8 0 0 0-8 8c0 5.7 8 12 8 12s8-6.3 8-12a8 8 0 0 0-8-8Zm0 5a3 3 0 1 1 0 6 3 3 0 0 1 0-6Z"/></svg>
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
