---
title: Blog
subtitle: "Welcome to my personal blog"
layout: page
permalink: /blog/
---

<div class="blog-index">

  <div class="blog-intro">
    <p class="muted">
    </p>
  </div>

  <!-- BLOG SEARCH -->
  <div class="blog-search-wrap">
    <div class="blog-search">
      <span class="blog-search-icon" aria-hidden="true">⌕</span>
      <input
        id="blogSearch"
        class="blog-search-input"
        type="search"
        placeholder="Search posts by title, tags, or keywords (e.g., me, memory, notes, etc)"
        autocomplete="off"
      />
      <button id="blogSearchClear" class="blog-search-clear" type="button" aria-label="Clear search">
        ×
      </button>
    </div>
    <div id="blogSearchMeta" class="blog-search-meta"></div>
  </div>

  <hr class="blog-separator">

  <div class="blog-list">
    {% comment %} Get only published posts from the _posts folder {% endcomment %}
    {% assign posts_to_show = site.posts | where_exp: "item", "item.path contains '_posts'" %}
    
    {% for post in posts_to_show %}
      {% include post_item.html post=post %}
    {% endfor %}
  </div>

  <div id="blogNoResults" class="blog-no-results" hidden>
    No posts match your search.
  </div>

  {% if paginator %}
    <div class="blog-pagination">
      {% if paginator.previous_page %}
        <a class="btn secondary" href="{{ paginator.previous_page_path }}">Newer</a>
      {% endif %}
      {% if paginator.next_page %}
        <a class="btn secondary" href="{{ paginator.next_page_path }}">Older</a>
      {% endif %}
    </div>
  {% endif %}

</div>

<script>
document.addEventListener("DOMContentLoaded", () => {
  const input = document.getElementById("blogSearch");
  const clearBtn = document.getElementById("blogSearchClear");
  const items = Array.from(document.querySelectorAll(".post-item"));
  const meta = document.getElementById("blogSearchMeta");
  const noRes = document.getElementById("blogNoResults");

  if (!input || items.length === 0) return;

  const normalize = (s) => (s || "").toString().toLowerCase().trim();

  function applyFilter() {
    const q = normalize(input.value);
    const terms = q.split(/\s+/).filter(Boolean);

    let shown = 0;

    for (const item of items) {
      const hay =
        normalize(item.dataset.title) + " " +
        normalize(item.dataset.tags) + " " +
        normalize(item.dataset.cats) + " " +
        normalize(item.dataset.excerpt);

      const ok = terms.length === 0 ? true : terms.every(t => hay.includes(t));

      item.style.display = ok ? "" : "none";
      if (ok) shown++;
    }

    if (meta) {
      // Changed: Use item.dataset.url instead of getAttribute('href')
      const uniqueUrls = new Set();
      items.forEach(item => {
        if (item.style.display !== "none") {
          uniqueUrls.add(item.dataset.url);
        }
      });

      meta.textContent = terms.length
        ? `${shown} / ${items.length} shown`
        : `${uniqueUrls.size} posts`;
    }

    if (noRes) noRes.hidden = shown !== 0;
    if (clearBtn) clearBtn.style.visibility = q ? "visible" : "hidden";
  }

  input.addEventListener("input", applyFilter);
  clearBtn?.addEventListener("click", () => {
    input.value = "";
    input.focus();
    applyFilter();
  });

  applyFilter();
});
</script>
