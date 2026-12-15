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

  /* wide screens: the dashboard breaks out of the site's text column, centred, at its own width (1120px) */
  @media (min-width: 1160px) {
    .stars-frame {
      width: 1120px;
      margin-left: 50%;
      transform: translateX(-50%);
    }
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
