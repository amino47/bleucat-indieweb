---
title: Search
---

<link href="/pagefind/pagefind-ui.css" rel="stylesheet">
<script src="/pagefind/pagefind-ui.js"></script>

<div class="search-container">
  <div id="search"></div>
</div>

<script>
  window.addEventListener('DOMContentLoaded', () => {
    new PagefindUI({
      element: "#search",
      showSubResults: true,
      showImages: false,
      excerptLength: 30,
      filter: {},
      processResult: function(result) {
        // Boost posts in results
        if (result.url.includes('/posts/')) {
          result.meta.score = (result.meta.score || 0) * 1.5;
        }
        return result;
      }
    });
  });
</script>

<noscript>
  <p>Search requires JavaScript. In the meantime, browse the <a href="/posts/">full post archive</a>.</p>
</noscript>

<hr>
