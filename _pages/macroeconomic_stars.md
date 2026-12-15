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
  /* the dashboard is wider than the site's text column: centred on the page, up to 1120px (the dashboard's own width) */
  .stars-frame {
    display: block;
    width: min(1120px, calc(100vw - 32px));
    height: 1600px;
    margin-left: 50%;
    transform: translateX(-50%);
    border: 0;
  }
</style>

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
