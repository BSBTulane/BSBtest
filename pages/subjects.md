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
    background: #ffffff;
    color: #1c1917;
    font-family: "Figtree", Arial, sans-serif;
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
    min-height: 468px;
    margin-left: calc(50% - 50vw);
    margin-right: calc(50% - 50vw);
    padding: 78px 24px;

    display: flex;
    align-items: center;
    justify-content: center;

    background:
      url("{{ '/assets/img/bsb/Copy-of-This-Beautiful-Sisterhood-of-Books-6.png' | relative_url }}")
      center center / cover no-repeat;
  }

  .bsb-keywords-intro-inner {
    width: min(1268px, 100%);
    margin: 0 auto;
    padding: 54px 18px 50px;

    background: rgba(128, 161, 158, 0.58);
  }

  .bsb-keywords-intro h1 {
    margin: 0 0 46px;
    color: #1c1917;

    font-family: "DM Sans", Arial, sans-serif;
    font-size: clamp(44px, 4vw, 58px);
    font-weight: 400;
    line-height: 1.08;
  }

  .bsb-keywords-intro p {
    margin: 0;
    color: #1c1917;

    font-family: "Figtree", Arial, sans-serif;
    font-size: clamp(19px, 1.55vw, 24px);
    font-weight: 400;
    line-height: 1.45;
  }

  /* ==================================================
     COLLECTIONBUILDER CLOUD
     ================================================== */

  body.bsb-keywords-body #cloud-div-subject-creator {
    position: relative;

    /* Full-screen keyword section: break out of CollectionBuilder's container */
    width: 100vw;
    min-height: 100vh;
    margin: 0 calc(50% - 50vw) !important;
    padding: 76px clamp(28px, 6vw, 110px) 92px !important;

    display: flex;
    flex-wrap: wrap;
    align-content: center;
    align-items: center;
    justify-content: center;
    gap: 14px;

    background: #faf9f6 !important;
    border: 0 !important;
    border-radius: 0 !important;
    box-shadow: none !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator::before {
    content: "Browse Keywords";
    display: block;
    flex: 0 0 100%;
    width: 100%;
    max-width: none;
    margin: 0 0 18px;
    color: #1c1917;
    font-family: "DM Sans", Arial, sans-serif;
    font-size: clamp(27px, 2.4vw, 36px);
    font-weight: 600;
    line-height: 1.2;
    text-align: left;
  }

  body.bsb-keywords-body #cloud-div-subject-creator::after {
    content: "Larger terms appear more frequently in the collection.";
    display: block;
    flex: 0 0 100%;
    width: 100%;
    max-width: none;
    order: -1;
    margin: 0 0 18px;
    padding-bottom: 22px;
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

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud7,
  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud8 {
    padding: 11px 17px !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud9,
  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud10 {
    padding: 13px 20px !important;
  }

  /*
    Keep frequency visible, but make the size range more controlled
    than CollectionBuilder's default cloud.
  */
  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud1 {
    font-size: 11px !important;
    font-weight: 400 !important;
    opacity: 0.82;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud2 {
    font-size: 12px !important;
    font-weight: 400 !important;
    opacity: 0.86;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud3 {
    font-size: 14px !important;
    font-weight: 400 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud4 {
    font-size: 16px !important;
    font-weight: 500 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud5 {
    font-size: 19px !important;
    font-weight: 500 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud6 {
    font-size: 23px !important;
    font-weight: 500 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud7 {
    font-size: 28px !important;
    font-weight: 600 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud8 {
    font-size: 34px !important;
    font-weight: 600 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud9 {
    font-size: 42px !important;
    font-weight: 700 !important;
  }

  body.bsb-keywords-body #cloud-div-subject-creator .tagcloud10 {
    font-size: 52px !important;
    font-weight: 700 !important;
    line-height: 1.05 !important;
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
      min-height: 340px;
      padding: 46px 20px;
    }

    .bsb-keywords-intro-inner {
      padding: 38px 22px 34px;
    }

    .bsb-keywords-intro h1 {
      margin-bottom: 28px;
    }

    body.bsb-keywords-body #cloud-div-subject-creator {
      min-height: 100vh;
      gap: 9px;
      margin: 0 calc(50% - 50vw) !important;
      padding: 52px 20px 64px !important;
    }

    body.bsb-keywords-body #cloud-div-subject-creator a {
      padding: 8px 11px !important;
    }

    body.bsb-keywords-body #cloud-div-subject-creator .tagcloud8 {
      font-size: 25px !important;
    }

    body.bsb-keywords-body #cloud-div-subject-creator .tagcloud9 {
      font-size: 31px !important;
    }

    body.bsb-keywords-body #cloud-div-subject-creator .tagcloud10 {
      font-size: 38px !important;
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

  /* ==================================================
     SHARED BSB FOOTER
     ================================================== */

  .bsb-keywords-footer-wrap {
    display: none;
    width: 100vw;
    max-width: none;
    margin-left: calc(50% - 50vw);
    margin-right: calc(50% - 50vw);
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

  /*
    The cloud layout inserts the generated keyword cloud after page content.
    Move the shared BSB footer beneath that generated section so the page ends
    with the same BSB divider + black footer used throughout the site.
  */
  const footerWrap = document.querySelector(".bsb-keywords-footer-wrap");
  if (cloud && footerWrap) {
    cloud.insertAdjacentElement("afterend", footerWrap);
    footerWrap.style.display = "block";
  }
});
</script>

<section class="bsb-keywords-intro">
  <div class="bsb-keywords-intro-inner">
    <h1>Keywords</h1>
    <p>
      Recovering the 1884 Woman’s Literary Department for the
      21<sup>st</sup> Century
    </p>
  </div>
</section>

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

<div class="bsb-keywords-source-note">
  ## Browse Keywords

  Use this word cloud visualization to browse keywords and subjects.
  Word size is determined by frequency and all words link to a corresponding collection search.
</div>

<div class="bsb-keywords-footer-wrap">
  {% include bsb-footer.html %}
</div>

