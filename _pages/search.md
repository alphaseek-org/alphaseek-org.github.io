---
layout: single
title: Search
---

<div id="search-container">
<label for="search-input">Search reports / 搜索报告</label>
<input type="search" id="search-input" placeholder="Search..." autocomplete="off">
<ol id="results-container" aria-live="polite"></ol>
</div>

<!-- Script pointing to search-script.js -->
<script src="{{ "/search.js" | relative_url }}" type="text/javascript"></script>

<!-- Configuration -->
<script type="text/javascript">
SimpleJekyllSearch({
  searchInput: document.getElementById('search-input'),
  resultsContainer: document.getElementById('results-container'),
  json: {{ '/search.json' | relative_url | jsonify }},
  searchResultTemplate: '<li><a href="{url}" title="{description}">{title}</a></li>',
  noResultsText: 'No results found',
  limit: 10,
  fuzzy: false,
  exclude: ['Welcome']
})
</script>
