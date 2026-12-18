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
  .stars-frame {
    display: block;
    width: 100%;
    height: 1600px;
    border: 0;
  }
</style>

<iframe id="stars-frame" class="stars-frame" scrolling="no" src="https://claudiolissona.github.io/macroeconomic-stars/ea-output-gap/?embed#ea-og" title="Macroeconomic Stars: Euro Area output gap"></iframe>

<script>
  // The dashboard reports its height (the frame fits it, no inner scrolling) and takes this site's light/dark theme and background colour.
  (function () {
    const frame = document.getElementById("stars-frame");
    const sendTheme = () => frame.contentWindow.postMessage({ stars: "theme", theme: document.documentElement.getAttribute("data-theme"), bg: getComputedStyle(document.body).backgroundColor }, "https://claudiolissona.github.io");
    window.addEventListener("message", (e) => {
      if (e.origin !== location.origin || !e.data || e.data.stars !== "height") return;   // Safari reports the wrong e.source, so check the origin
      frame.style.height = e.data.h + 2 + "px";                // the whole dashboard, so the frame never scrolls
    });
    frame.addEventListener("load", sendTheme);
    new MutationObserver(() => { sendTheme(); setTimeout(sendTheme, 500); }).observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme"] });
  })();
</script>
