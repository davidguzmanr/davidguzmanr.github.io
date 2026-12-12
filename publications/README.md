---
layout: page
title: Publications
description: >
  Here you should be able to find everything you need to know to accomplish the most common tasks when blogging with Hydejack.
hide_description: true
sitemap: false
permalink: /publications/
---

<style>
  /* Target only this “Publications” page’s paragraphs and force‐justify them */
  .layout-page p {
    text-align: justify;
  }
</style>

Here is my [Google Scholar](https://scholar.google.com/citations?user=pdzhBdoAAAAJ&hl=en&authuser=1) and [ACL Anthology](https://aclanthology.org/people/d/david-guzman/).

{% comment %} The papers live in `_data/publications.yml`; the styles are in `_sass/my-style.scss`. {% endcomment %}
<ul class="pub-list" id="pub-list">
{%- for pub in site.data.publications %}
  {%- assign bib_id = "pub-bib-" | append: forloop.index %}
  <li class="pub">
    <div class="pub__venue"><span class="pub__badge">{{ pub.badge | escape }}</span></div>
    <div class="pub__body">
      <div class="pub__title">{{ pub.title | escape }}</div>
      <div class="pub__authors">{{ pub.authors | escape | replace: "David Guzmán", "<strong>David Guzmán</strong>" }}</div>
      <div class="pub__where"><em>{{ pub.venue | escape }}</em>{% if pub.note %}, {{ pub.note | escape }}{% endif %}</div>
      <div class="pub__links">
        {%- if pub.doi %}
        <a class="pub__btn no-hover no-mark-external" href="https://doi.org/{{ pub.doi }}">DOI</a>
        {%- endif %}
        {%- if pub.arxiv %}
        <a class="pub__btn no-hover no-mark-external" href="https://arxiv.org/abs/{{ pub.arxiv }}">arXiv</a>
        {%- endif %}
        {%- if pub.bibtex %}
        <button type="button" class="pub__btn" aria-expanded="false" aria-controls="{{ bib_id }}">Bib</button>
        {%- endif %}
        {%- if pub.pdf %}
        <a class="pub__btn no-hover no-mark-external" href="{{ pub.pdf }}">PDF</a>
        {%- endif %}
      </div>
      {%- if pub.bibtex %}
      <div class="pub__bib" id="{{ bib_id }}" hidden>
        <div class="pub__bib-bar"><span>BibTeX</span><button type="button" class="pub__copy">Copy</button></div>
        {% highlight bibtex %}{{ pub.bibtex | strip }}{% endhighlight %}</div>
      {%- endif %}
    </div>
  </li>
{%- endfor %}
</ul>

<script>
  /* "Bib" buttons show or hide the BibTeX record under a paper; "Copy" puts the
     record on the clipboard.
     Hydejack re-runs this script every time the page is opened through its
     push-state navigation, so everything is kept inside this function scope.
     Hydejack's HTML compressor also collapses this block onto one line in
     production: use block comments only and end every statement with ";". */
  (function () {
    'use strict';

    var list = document.getElementById('pub-list');
    if (!list) return;

    /* Fallback for browsers or pages (plain http) without the Clipboard API. */
    function copyWithSelection(text) {
      var area = document.createElement('textarea');
      area.value = text;
      area.setAttribute('readonly', '');
      area.style.position = 'fixed';
      area.style.opacity = '0';
      document.body.appendChild(area);
      area.select();
      var ok = false;
      try { ok = document.execCommand('copy'); } catch (error) { ok = false; }
      document.body.removeChild(area);
      return ok;
    }

    function copyText(text) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        return navigator.clipboard.writeText(text).then(
          function () { return true; },
          function () { return copyWithSelection(text); }
        );
      }
      return Promise.resolve(copyWithSelection(text));
    }

    function flash(button, label) {
      button.textContent = label;
      clearTimeout(button.resetTimer);
      button.resetTimer = setTimeout(function () { button.textContent = 'Copy'; }, 1600);
    }

    list.addEventListener('click', function (event) {
      var copy = event.target.closest('.pub__copy');
      if (copy) {
        var code = copy.closest('.pub__bib').querySelector('code');
        if (!code) return;
        copyText(code.textContent.trim() + '\n').then(function (ok) {
          flash(copy, ok ? 'Copied' : 'Copy failed');
        });
        return;
      }

      var button = event.target.closest('.pub__btn[aria-controls]');
      if (!button) return;
      var panel = document.getElementById(button.getAttribute('aria-controls'));
      if (!panel) return;
      var show = panel.hidden;
      panel.hidden = !show;
      button.setAttribute('aria-expanded', show ? 'true' : 'false');
    });
  })();
</script>
