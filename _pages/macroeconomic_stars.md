---
page_id: macroeconomic-stars
layout: page
permalink: /stars/
title: Macroeconomic Stars
description:
subtitle:
nav: true
nav_order: 4 # last in the menu, after Data
---

<style>
  .stars-intro {
    margin-bottom: 20px;
    line-height: 1.5;
  }

  .stars-frame {
    width: 100%;
    height: 1600px;
    border: 0;
  }
</style>

<div class="stars-intro">
  <div style="margin-bottom: 10px;">
    Timely, model-based estimates of macroeconomic "stars": quantities such as potential output that cannot be observed and must be estimated.
    The page shows a nowcast, a two-year projection and confidence bands, and is updated every quarter as new data arrive.
  </div>
  <div style="margin-bottom: 10px;">
    The estimates extend the methodology of <i>Measuring the Euro Area Output Gap</i> (M. Barigozzi, C. Lissona, M. Luciani, <a href="https://doi.org/10.1016/j.euroecorev.2026.105412">European Economic Review</a>, 2026).
    Methodology, data and past releases are available <a href="https://github.com/claudiolissona/macroeconomic-stars">here</a>.
  </div>
</div>

<iframe id="stars-frame" class="stars-frame" src="https://claudiolissona.github.io/macroeconomic-stars/ea-output-gap/?embed#ea-og" title="Macroeconomic Stars: Euro Area output gap"></iframe>

<script>
  // The dashboard reports its height (the frame fits it, no inner scrolling) and takes this site's light/dark theme.
  (function () {
    const frame = document.getElementById("stars-frame");
    const sendTheme = () => frame.contentWindow.postMessage({ stars: "theme", theme: document.documentElement.getAttribute("data-theme") }, "https://claudiolissona.github.io");
    window.addEventListener("message", (e) => {
      if (e.source !== frame.contentWindow || !e.data || e.data.stars !== "height") return;
      frame.style.height = e.data.h + "px";
    });
    frame.addEventListener("load", sendTheme);
    new MutationObserver(sendTheme).observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme"] });
  })();
</script>
