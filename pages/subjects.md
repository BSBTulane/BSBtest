---
title: Keywords
layout: cloud
permalink: /subjects.html
# Default subject page is configured in "_data/theme.yml"
# leave cloud-fields as "site.data.theme.subjects-fields"
# a cloud visualization will be added below the content in this file
cloud-fields: site.data.theme.subjects-fields
---

<style>
  body.bsb-keywords-body {
    background:
      linear-gradient(rgba(255, 255, 255, 0.81), rgba(255, 255, 255, 0.81)),
      url("{{ '/assets/img/bsb/Copy-of-This-Beautiful-Sisterhood-of-Books-3.png' | relative_url }}")
      center top / cover no-repeat;
    color: #1c1917;
    font-family: "Figtree", Arial, sans-serif;
  }

  body.bsb-keywords-body main#maincontent {
    background:
      linear-gradient(rgba(255, 255, 255, 0.81), rgba(255, 255, 255, 0.81)),
      url("{{ '/assets/img/bsb/Copy-of-This-Beautiful-Sisterhood-of-Books-3.png' | relative_url }}")
      center center / cover no-repeat;
  }

  body.bsb-keywords-body #maincontent > .container,
  body.bsb-keywords-body main > .container {
    width: 100%;
    max-width: 1180px;
    margin-left: auto;
    margin-right: auto;
    padding-left: 28px;
    padding-right: 28px;
  }

  /* ==================================================
     FULL-WIDTH SHARED NAV
     ================================================== */

  .bsb-keywords-nav-wrap {
    width: 100vw;
    margin-left: calc(50% - 50vw);
    margin-right: calc(50% - 50vw);
    background: #ffffff;
  }

  /* ==================================================
     PAGE INTRO
     ================================================== */

  .bsb-keywords-intro {
    position: relative;
    width: 100vw;
    margin-left: calc(50% - 50vw);
    margin-right: calc(50% - 50vw);
    padding: 78px 28px 64px;
    overflow: hidden;
    background:
      linear-gradient(rgba(255, 255, 255, 0.84), rgba(255, 255, 255, 0.84)),
      url("{{ '/assets/img/bsb/Copy-of-This-Beautiful-Sisterhood-of-Books-3.png' | relative_url }}")
      center center / cover no-repeat;
  }

  .bsb-keywords-intro::after {
    content: "";
    position: absolute;
    right: -85px;
    bottom: -120px;
    width: 330px;
    height: 330px;
    border: 1px solid rgba(212, 175, 55, 0.24);
    border-radius: 50%;
    box-shadow:
      0 0 0 38px rgba(212, 175, 55, 0.045),
      0 0 0 76px rgba(128, 161, 158, 0.035);
    pointer-events: none;
  }

  .bsb-keywords-intro-inner {
    position: relative;
    z-index: 1;
    width: min(1124px, 100%);
    margin: 0 auto;
  }

  .bsb-keywords-kicker {
    margin: 0 0 14px;
    color: #70786b;
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 0.16em;
    text-transform: uppercase;
  }

  .bsb-keywords-intro h1 {
    margin: 0 0 18px;
    color: #1c1917;
    font-family: "DM Sans", Arial, sans-serif;
    font-size: clamp(42px, 5vw, 64px);
    font-weight: 600;
    line-height: 1.05;
  }

  .bsb-keywords-intro p {
    max-width: 760px;
    margin: 0;
    color: #57524d;
    font-size: clamp(19px, 1.55vw, 23px);
    line-height: 1.55;
  }

  .bsb-keywords-rule {
    width: 104px;
    height: 3px;
    margin: 28px 0 0;
    border: 0;
    background: #d4af37;
  }

  /* ==================================================
     COLLECTIONBUILDER CLOUD
     ================================================== */

  body.bsb-keywords-body #cloud-div-subject-creator {
    position: relative;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 12px;

    width: 100%;
    margin: 54px auto 86px !important;
    padding: 44px 36px !important;

    background: rgba(250, 249, 246, 0.88) !important;
    border: 1px solid rgba(164, 174, 150, 0.48) !important;
    border-radius: 12px !important;
    box-shadow: 0 14px 36px rgba(28, 25, 23, 0.07);
  }

  body.bsb-keywords-body #cloud-div-subject-creator::before {
    content: "Browse Keywords";
    flex: 0 0 100%;
    margin: 0 0 4px;
    color: #1c1917;
    font-family: "DM Sans", Arial, sans-serif;
    font-size: clamp(27px, 2.4vw, 36px);
    font-weight: 600;
    line-height: 1.2;
    text-align: left;
  }

  body.bsb-keywords-body #cloud-div-subject-creator::after {
    content: "Larger terms appear more frequently in the collection.";
    flex: 0 0 100%;
    order: -1;
    margin: 0 0 16px;
    padding-bottom: 20px;
    border-bottom: 1px solid rgba(28, 25, 23, 0.10);
    color: #6d6862;
    font-size: 15px;
    line-height: 1.5;
    text-align: left;
  }

  body.bsb-keywords-body #cloud-div-subject-creator a {
    display: inline-flex !important;
    align-items: center;
    justify-content: center;

    margin: 0 !important;
    padding: 9px 14px !important;

    background: #97c0bc !important;
    border: 0 !important;
    border-radius: 7px !important;

    color: #0a0a0a !important;
    font-family: "Figtree", Arial, sans-serif !important;
    font-weight: 500 !important;
    line-height: 1.25 !important;
    text-decoration: none !important;
    white-space: normal;

    box-shadow: none !important;

    transition:
      transform 0.16s ease,
      background-color 0.16s ease,
      border-color 0.16s ease,
      box-shadow 0.16s ease;
  }

  body.bsb-keywords-body #cloud-div-subject-creator a:nth-of-type(4n + 2) {
    background: #a9c8c4 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator a:nth-of-type(4n + 3) {
    background: #b9c3ad !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator a:nth-of-type(4n) {
    background: #c9b2c0 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator a:hover,
  body.bsb-keywords-body #cloud-div-subject-creator a:focus-visible {
    transform: translateY(-2px);
    background: #80a19e !important;
    border-color: transparent !important;
    color: #0a0a0a !important;
    box-shadow: 0 8px 18px rgba(28, 25, 23, 0.09) !important;
    outline: none;
  }

  /*
    Keep frequency visible, but make the size range more controlled
    than CollectionBuilder's default cloud.
  */
  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud1,
  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud2 {
    font-size: 14px !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud3,
  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud4 {
    font-size: 16px !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud5,
  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud6 {
    font-size: 19px !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud7,
  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud8 {
    font-size: 22px !important;
    font-weight: 600 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud9 {
    font-size: 26px !important;
    font-weight: 600 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud10 {
    font-size: 30px !important;
    font-weight: 600 !important;
  }

  /* Hide any original Markdown heading/description that the cloud
     layout may style outside our custom intro. */
  body.bsb-keywords-body .bsb-keywords-source-note {
    display: none;
  }

  @media (max-width: 700px) {
    body.bsb-keywords-body #maincontent > .container,
    body.bsb-keywords-body main > .container {
      padding-left: 20px;
      padding-right: 20px;
    }

    .bsb-keywords-intro {
      padding: 58px 20px 48px;
    }

    body.bsb-keywords-body #cloud-div-subject-creator {
      gap: 9px;
      margin-top: 38px !important;
      padding: 28px 18px !important;
    }

    body.bsb-keywords-body #cloud-div-subject-creator a {
      padding: 8px 11px !important;
    }

    body.bsb-keywords-body #cloud-div-subject-creator .tagcloud9 {
      font-size: 23px !important;
    }

    body.bsb-keywords-body #cloud-div-subject-creator .tagcloud10 {
      font-size: 26px !important;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    body.bsb-keywords-body #cloud-div-subject-creator a {
      transition: none;
    }

    body.bsb-keywords-body #cloud-div-subject-creator a:hover,
    body.bsb-keywords-body #cloud-div-subject-creator a:focus-visible {
      transform: none;
    }
  }
</style>

<script>
document.addEventListener("DOMContentLoaded", function () {
  document.body.classList.add("bsb-keywords-body");

  /* Hide CollectionBuilder's default navigation so the BSB nav is used. */
  [
    "#header",
    "header#header",
    ".site-header",
    "nav.navbar",
    ".navbar"
  ].forEach(function (selector) {
    document.querySelectorAll(selector).forEach(function (element) {
      if (!element.classList.contains("bsb-search-nav")) {
        element.style.display = "none";
      }
    });
  });

  /*
    Display-only capitalization.
    The href values are NOT modified, so CollectionBuilder searches
    continue to use the original metadata terms exactly as stored.
  */
  function smartTitleCase(value) {
    const smallWords = new Set([
      "a", "an", "and", "as", "at", "but", "by", "for",
      "in", "of", "on", "or", "the", "to", "vs", "with"
    ]);

    const lower = value.toLowerCase();

    return lower.replace(/[A-Za-z]+(?:['’][A-Za-z]+)?\.?/g, function (word, offset, fullText) {
      const plain = word.replace(/\.$/, "");
      const before = offset > 0 ? fullText.charAt(offset - 1) : "";
      const shouldStayLower =
        smallWords.has(plain) &&
        offset !== 0 &&
        before !== "(" &&
        before !== "[";

      if (shouldStayLower) {
        return word;
      }

      return word.charAt(0).toUpperCase() + word.slice(1);
    });
  }

  function formatKeywordLabels() {
    const cloud = document.getElementById("cloud-div-subject-creator");
    if (!cloud) return;

    cloud.querySelectorAll("a").forEach(function (link) {
      if (!link.dataset.bsbFormatted) {
        link.textContent = smartTitleCase(link.textContent.trim());
        link.dataset.bsbFormatted = "true";
      }
    });
  }

  formatKeywordLabels();

  const cloud = document.getElementById("cloud-div-subject-creator");
  if (cloud) {
    const observer = new MutationObserver(formatKeywordLabels);
    observer.observe(cloud, { childList: true, subtree: true });
  }
});
</script>

<div class="bsb-keywords-nav-wrap">
  <nav class="bsb-search-nav" aria-label="Sisterhood navigation">
    <div class="bsb-search-nav-inner">

      <a href="{{ '/' | relative_url }}">Home</a>

      <div class="bsb-search-nav-dropdown">
        <a href="{{ '/search.html' | relative_url }}">
          Search the Sisterhood
          <span class="bsb-nav-arrow" aria-hidden="true">⌄</span>
        </a>

        <div class="bsb-search-nav-menu">
          <a href="{{ '/genres.html' | relative_url }}">Genres</a>
          <a href="{{ '/subjects.html' | relative_url }}" aria-current="page">Keywords</a>
          <a href="{{ '/locations.html' | relative_url }}">States</a>
          <a href="{{ '/authors/' | relative_url }}">Authors</a>
        </div>
      </div>

      <a href="{{ '/study.html' | relative_url }}">Study the Sisterhood</a>
      <a href="{{ '/teach.html' | relative_url }}">Teach the Sisterhood</a>
      <a href="{{ '/join.html' | relative_url }}">Join the Sisterhood</a>

    </div>
  </nav>
</div>

<section class="bsb-keywords-intro">
  <div class="bsb-keywords-intro-inner">
    <p class="bsb-keywords-kicker">Search the Sisterhood</p>
    <h1>Keywords</h1>
    <p>
      Explore recurring people, themes, subjects, and ideas across the
      Sisterhood collection. Select any keyword to view matching records.
    </p>
    <hr class="bsb-keywords-rule">
  </div>
</section>

<div class="bsb-keywords-source-note">
  ## Browse Keywords

  Use this word cloud visualization to browse keywords and subjects.
  Word size is determined by frequency and all words link to a corresponding collection search.
</div>
