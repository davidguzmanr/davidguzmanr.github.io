---
layout: page
title: Photography
description: >
  Here you should be able to find everything you need to know to accomplish the most common tasks when blogging with Hydejack.
hide_description: true
sitemap: false
permalink: /photography/
# Layout. Rows are packed by shape: the aspect ratios (width / height) of the
# photos in a row add up to roughly `row_ratio` (larger = more, smaller photos
# per row). Setting `photos_per_row` to 2 instead gives a strict two-column
# version where every row holds exactly two photos; 0 keeps the shape packing.
row_ratio: 3.2
photos_per_row: 0
# Photos shown in the gallery, in order. `title` and `location` feed the hover
# caption and the lightbox (location is optional). `width` and `height` are the
# pixel dimensions and are required: the layout is computed from them at build
# time, so the page renders correctly before any image has loaded.
# To add a photo, drop it in assets/photos/ and append it here. Get its size with
#   python3 -c "from PIL import Image; print(Image.open('assets/photos/NAME.jpg').size)"
photos:
  - { file: Hummingbird-3.jpg,                title: "Hummingbird",                                 location: "",                        width: 2048, height: 1365 }
  - { file: Zimapan-2.jpg,                    title: "Milky Way core",                              location: "Zimapán, Hidalgo",        width: 2048, height: 1365 }
  - { file: Hierve-el-Agua-2.jpg,             title: "Mezcal distillery",                           location: "Oaxaca",                  width: 2011, height: 1454 }
  - { file: Guelaguetza-1.jpg,                title: "Guelaguetza",                                 location: "Oaxaca",                  width: 2048, height: 1128 }
  - { file: Xochimilco-3.jpg,                 title: "Sunrise",                                     location: "Xochimilco, Mexico City", width: 1201, height: 1201 }
  - { file: Tadoussac.jpg,                    title: "Whale fluke",                                 location: "Tadoussac, Québec",       width: 2048, height: 1365 }
  - { file: Moon-HDR.jpg,                     title: "Moon (HDR)",                                  location: "",                        width: 2048, height: 2048 }
  - { file: Zimapan-1.jpg,                    title: "Milky Way over Zimapán Dam",                  location: "Zimapán, Hidalgo",        width: 1010, height: 2048 }
  - { file: Iztaccihuatl-1.jpg,               title: "Iztaccíhuatl above the clouds",               location: "Mexico City",             width: 2048, height: 844 }
  - { file: Dia-de-Muertos-1.jpg,             title: "Catrina",                                     location: "",                        width: 1365, height: 2048 }
  - { file: Camilo-1.jpg,                     title: "Camilo",                                      location: "",                        width: 2048, height: 1365 }
  - { file: Hummingbird-5.jpg,                title: "Hummingbird",                                 location: "",                        width: 1828, height: 1200 }
  - { file: Angel-de-la-Independencia-1.jpg,  title: "Sunset behind the Ángel de la Independencia", location: "Mexico City",             width: 1216, height: 1902 }
  - { file: Dia-de-Muertos-2.jpg,             title: "Catrina",                                     location: "",                        width: 2048, height: 1609 }
  - { file: Hummingbird-1.jpg,                title: "Hummingbird",                                 location: "",                        width: 1728, height: 1332 }
  - { file: Clouds-1.jpg,                     title: "Clouds",                                      location: "",                        width: 2048, height: 1520 }
  - { file: Hierve-el-Agua-1.jpg,             title: "Hierve el Agua",                              location: "Oaxaca",                  width: 2048, height: 1312 }
  - { file: Montreal-Fall-2.jpg,              title: "Autumn",                                      location: "Montréal, Québec",        width: 1365, height: 2048 }
  - { file: Montreal-Fall-1.jpg,              title: "Autumn",                                      location: "Montréal, Québec",        width: 2048, height: 1268 }
  - { file: Montreal-Fall-3.jpg,              title: "Autumn",                                      location: "Montréal, Québec",        width: 2048, height: 1348 }
---

<style>
  /* Target only this page’s paragraphs and force‐justify them */
  .layout-page p {
    text-align: justify;
  }
</style>

When I am not working or doing research, I really like taking photos, especially **landscapes**, **astrophotography** and **moon/sun alignments**. Here are a few photos that I like.

<p class="photo-gallery__meta">Click a photo to view it full size</p>

<!-- ======= PHOTO GALLERY =======
  Pass 1: pack photos into rows. With `photos_per_row`, a new row starts every
  N photos. Otherwise a photo joins the current row while the row's ratio sum
  stays closer to `row_ratio` with it than without it. Row starts are recorded
  as ",i," tokens in `breaks`. `target` ends up as the ratio sum of a typical
  full row; the CSS uses it to size a short final row.
  Styles live in _sass/my-style.scss (.photo-gallery, .photo-lightbox). -->
{%- assign per_row = page.photos_per_row | default: 0 | plus: 0 -%}
{%- assign target = page.row_ratio | default: 3.2 | times: 1.0 -%}
{%- assign breaks = "," -%}
{%- assign row_sum = 0.0 -%}
{%- assign last_start = 0 -%}
{%- assign full_sum = 0.0 -%}
{%- assign full_rows = 0 -%}
{%- for photo in page.photos -%}
  {%- assign ratio = photo.width | times: 1.0 | divided_by: photo.height -%}
  {%- assign new_row = false -%}
  {%- if per_row > 0 -%}
    {%- assign position = forloop.index0 | modulo: per_row -%}
    {%- if forloop.index0 > 0 and position == 0 -%}{%- assign new_row = true -%}{%- endif -%}
  {%- else -%}
    {%- assign half = ratio | divided_by: 2.0 -%}
    {%- assign with_half = row_sum | plus: half -%}
    {%- if row_sum > 0 and with_half > target -%}{%- assign new_row = true -%}{%- endif -%}
  {%- endif -%}
  {%- if new_row -%}
    {%- assign breaks = breaks | append: forloop.index0 | append: "," -%}
    {%- assign full_sum = full_sum | plus: row_sum -%}
    {%- assign full_rows = full_rows | plus: 1 -%}
    {%- assign row_sum = 0.0 -%}
    {%- assign last_start = forloop.index0 -%}
  {%- endif -%}
  {%- assign row_sum = row_sum | plus: ratio -%}
{%- endfor -%}
{%- assign in_last = page.photos | size | minus: last_start -%}
{%- if per_row > 0 -%}
  {%- comment -%} Fixed count per row: a full row is as wide as the average completed row. {%- endcomment -%}
  {%- if in_last == per_row -%}
    {%- assign full_sum = full_sum | plus: row_sum -%}
    {%- assign full_rows = full_rows | plus: 1 -%}
  {%- endif -%}
  {%- if full_rows > 0 -%}
    {%- assign target = full_sum | divided_by: full_rows -%}
  {%- else -%}
    {%- assign target = row_sum -%}
  {%- endif -%}
{%- endif -%}
{%- comment -%} A final row well short of a full one is left-aligned at normal height. {%- endcomment -%}
{%- assign short_limit = target | times: 0.7 -%}
{%- assign last_is_short = false -%}
{%- if row_sum < short_limit -%}{%- assign last_is_short = true -%}{%- endif -%}
{%- if per_row > 0 and in_last == per_row -%}{%- assign last_is_short = false -%}{%- endif -%}
<!-- Pass 2: emit the rows. -->
<div class="photo-gallery" id="photo-gallery" style="--target: {{ target | round: 3 }}">
{%- for photo in page.photos -%}
  {%- assign key = forloop.index0 | prepend: "," | append: "," -%}
  {%- assign row_class = "photo-gallery__row" -%}
  {%- if last_is_short and forloop.index0 == last_start -%}
    {%- assign row_class = row_class | append: " photo-gallery__row--short" -%}
  {%- endif -%}
  {%- if forloop.first %}
  <div class="{{ row_class }}">
  {%- elsif breaks contains key %}
  </div>
  <div class="{{ row_class }}">
  {%- endif -%}
  {%- assign ratio = photo.width | times: 1.0 | divided_by: photo.height | round: 4 -%}
  {%- assign src = "/assets/photos/" | append: photo.file | relative_url -%}
  {%- assign alt = photo.title -%}
  {%- if photo.location and photo.location != "" -%}{%- assign alt = alt | append: ", " | append: photo.location -%}{%- endif %}
    <a class="photo-gallery__item no-push-state" href="{{ src }}" style="--ratio: {{ ratio }}" data-title="{{ photo.title | escape }}" data-location="{{ photo.location | escape }}">
      <img src="{{ src }}" width="{{ photo.width }}" height="{{ photo.height }}" alt="{{ alt | escape }}"{% if forloop.index > 6 %} loading="lazy"{% endif %} decoding="async">
      <span class="photo-gallery__caption" aria-hidden="true">
        <span class="photo-gallery__title">{{ photo.title }}</span>
        {%- if photo.location and photo.location != "" %}
        <span class="photo-gallery__location">{{ photo.location }}</span>
        {%- endif %}
      </span>
    </a>
  {%- if forloop.last %}
  </div>
  {%- endif -%}
{%- endfor %}
</div>

<!-- ======= LIGHTBOX =======
  A native <dialog>: Escape closes it, focus stays inside, and it renders above
  the navbar without z-index games. The clicked thumbnail zooms into place and
  back again on close; arrow keys and swipes move between photos.
  Without JavaScript (or without <dialog> support) the links above simply open
  the full-size file. -->
<dialog class="photo-lightbox" id="photo-lightbox" aria-label="Photo viewer">
  <span class="photo-lightbox__counter" aria-live="polite"></span>
  <span class="photo-lightbox__spinner" aria-hidden="true"></span>
  <button type="button" class="photo-lightbox__btn photo-lightbox__close" data-action="close" aria-label="Close (Esc)">
    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18"/></svg>
  </button>
  <button type="button" class="photo-lightbox__btn photo-lightbox__prev" data-action="prev" aria-label="Previous photo (←)">
    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M15 5l-7 7 7 7"/></svg>
  </button>
  <figure class="photo-lightbox__figure">
    <img class="photo-lightbox__img" alt="" decoding="async">
    <figcaption class="photo-lightbox__caption">
      <span class="photo-lightbox__title"></span>
      <span class="photo-lightbox__location"></span>
    </figcaption>
  </figure>
  <button type="button" class="photo-lightbox__btn photo-lightbox__next" data-action="next" aria-label="Next photo (→)">
    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 5l7 7-7 7"/></svg>
  </button>
</dialog>

<script>
  /* Hydejack re-runs this script every time the page is opened through its
     push-state navigation, so everything is kept inside this function scope.
     Hydejack's HTML compressor also collapses this block onto one line in
     production: use block comments only and end every statement with ";". */
  (function () {
    'use strict';

    var gallery = document.getElementById('photo-gallery');
    var dialog = document.getElementById('photo-lightbox');
    if (!gallery || !dialog || typeof dialog.showModal !== 'function') return;

    var items = Array.prototype.slice.call(gallery.querySelectorAll('.photo-gallery__item'));
    if (!items.length) return;

    var img = dialog.querySelector('.photo-lightbox__img');
    var title = dialog.querySelector('.photo-lightbox__title');
    var location = dialog.querySelector('.photo-lightbox__location');
    var counter = dialog.querySelector('.photo-lightbox__counter');
    var root = document.documentElement;

    var canAnimate = typeof img.animate === 'function';
    var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    var ZOOM_IN = { duration: 420, easing: 'cubic-bezier(0.2, 0.8, 0.2, 1)', fill: 'both' };
    var ZOOM_OUT = { duration: 320, easing: 'cubic-bezier(0.4, 0, 0.2, 1)', fill: 'both' };
    var SLIDE_OUT = { duration: 130, easing: 'ease-in', fill: 'forwards' };
    var SLIDE_IN = { duration: 240, easing: 'cubic-bezier(0.2, 0.8, 0.2, 1)' };

    var current = 0;
    var pending = null;   /* index being switched to, until its swap completes */
    var token = 0;        /* invalidates pending loads when the user moves on */
    var closing = false;

    /* ---- helpers ---------------------------------------------------------- */

    /* Transform that makes an element laid out at `rect` appear at `target`
       (centre-based, so it works with the default transform-origin). */
    function transformTo(target, rect) {
      var sx = target.width / rect.width;
      var sy = target.height / rect.height;
      var dx = (target.left + target.width / 2) - (rect.left + rect.width / 2);
      var dy = (target.top + target.height / 2) - (rect.top + rect.height / 2);
      return 'translate(' + dx + 'px, ' + dy + 'px) scale(' + sx + ', ' + sy + ')';
    }

    function cancelAnimations() {
      if (typeof img.getAnimations === 'function') {
        img.getAnimations().forEach(function (a) { a.cancel(); });
      }
    }

    /* Runs `callback` once the image has its pixels; synchronously when the
       file is already in the browser cache (it is the same file as the
       thumbnail), otherwise after it loads. decode() avoids a blank first frame. */
    function whenReady(image, callback) {
      function go() {
        if (typeof image.decode === 'function') image.decode().then(callback, callback);
        else callback();
      }
      if (image.complete) { go(); return; }
      function done() {
        image.removeEventListener('load', done);
        image.removeEventListener('error', done);
        go();
      }
      image.addEventListener('load', done);
      image.addEventListener('error', done);
    }

    function preload(index) {
      var item = items[(index + items.length) % items.length];
      if (item) new Image().src = item.href;
    }

    /* Keeps the page from scrolling behind the dialog. The scrollbar is never
       removed (that would widen the viewport and shift Hydejack's sidebar and
       content, which are positioned relative to it): the class only hides the
       scrollbar thumb where the browser can reserve its gutter, and wheel,
       touch and keyboard scrolling are swallowed by the handlers below. */
    function lockScroll() {
      root.classList.add('photo-lightbox-open');
    }

    function unlockScroll() {
      root.classList.remove('photo-lightbox-open');
    }

    var SCROLL_KEYS = [' ', 'Spacebar', 'PageUp', 'PageDown', 'Home', 'End', 'ArrowUp', 'ArrowDown'];

    function setPhoto(index) {
      pending = null;
      current = (index + items.length) % items.length;
      var item = items[current];
      var thumb = item.querySelector('img');
      img.width = thumb.width;
      img.height = thumb.height;
      img.alt = thumb.alt;
      img.src = item.href;
      title.textContent = item.getAttribute('data-title') || '';
      location.textContent = item.getAttribute('data-location') || '';
      counter.textContent = (current + 1) + ' / ' + items.length;
      preload(current + 1);
      preload(current - 1);
    }

    /* ---- open: zoom from the thumbnail --------------------------------------- */

    function open(index) {
      if (dialog.open) return;
      var myToken = ++token;
      closing = false;
      pending = null;
      lockScroll();

      var item = items[index];
      var from = item.getBoundingClientRect(); /* measured after the lock */
      cancelAnimations();
      img.classList.add('is-hidden');
      setPhoto(index);
      if (!img.complete) dialog.classList.add('is-loading');
      dialog.showModal();

      /* Paint one frame in the closed state, then switch on the transitions. */
      void dialog.offsetWidth;
      dialog.classList.add('is-open');

      whenReady(img, function () {
        if (myToken !== token || !dialog.open) return;
        dialog.classList.remove('is-loading');
        img.classList.remove('is-hidden');
        if (!canAnimate || reduceMotion) return;
        var to = img.getBoundingClientRect();
        if (!to.width || !to.height) return;
        img.animate([
          { transform: transformTo(from, to) },
          { transform: 'none' }
        ], ZOOM_IN);
      });
    }

    /* ---- close: zoom back onto the thumbnail -------------------------------- */

    function close() {
      if (!dialog.open || closing) return;
      closing = true;
      token++;
      pending = null;
      dialog.classList.remove('is-open');
      dialog.classList.remove('is-loading');

      var item = items[current];
      var target = item.getBoundingClientRect();
      if (target.bottom < 0 || target.top > window.innerHeight) {
        /* Bring the thumbnail on screen while the page is still covered. */
        item.scrollIntoView({ block: 'center' });
        target = item.getBoundingClientRect();
      }

      function finish() {
        cancelAnimations();
        if (dialog.open) dialog.close();
      }

      cancelAnimations();
      var rect = img.getBoundingClientRect();
      if (!canAnimate || reduceMotion || img.classList.contains('is-hidden') || !rect.width) {
        finish();
        return;
      }
      var zoom = img.animate([
        { transform: 'none' },
        { transform: transformTo(target, rect) }
      ], ZOOM_OUT);
      zoom.finished.then(finish, finish);
      setTimeout(finish, ZOOM_OUT.duration + 100); /* safety net */
    }

    /* ---- previous / next: short directional slide ---------------------------- */

    function step(direction) {
      if (!dialog.open || closing) return;
      /* Count from the photo already on its way, so quick repeated presses add up. */
      var index = (pending === null ? current : pending) + direction;
      pending = ((index % items.length) + items.length) % items.length;
      var myToken = ++token;

      if (!canAnimate || reduceMotion) {
        setPhoto(index);
        img.classList.add('is-hidden');
        if (!img.complete) dialog.classList.add('is-loading');
        whenReady(img, function () {
          if (myToken !== token) return;
          dialog.classList.remove('is-loading');
          img.classList.remove('is-hidden');
        });
        return;
      }

      cancelAnimations();
      var out = img.animate([
        { opacity: 1, transform: 'none' },
        { opacity: 0, transform: 'translateX(' + (-28 * direction) + 'px)' }
      ], SLIDE_OUT);

      function swap() {
        if (myToken !== token) return;
        setPhoto(index);
        if (!img.complete) dialog.classList.add('is-loading');
        whenReady(img, function () {
          if (myToken !== token) return;
          dialog.classList.remove('is-loading');
          out.cancel();
          img.animate([
            { opacity: 0, transform: 'translateX(' + (28 * direction) + 'px)' },
            { opacity: 1, transform: 'none' }
          ], SLIDE_IN);
        });
      }
      out.finished.then(swap, function () {});
    }

    /* ---- wiring ------------------------------------------------------------- */

    items.forEach(function (item, index) {
      item.addEventListener('click', function (event) {
        /* Modified clicks keep their native meaning (open the file in a new tab, etc.). */
        if (event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;
        event.preventDefault();
        open(index);
      });
    });

    dialog.addEventListener('click', function (event) {
      var button = event.target.closest('[data-action]');
      if (button) {
        var action = button.getAttribute('data-action');
        if (action === 'prev') step(-1);
        else if (action === 'next') step(1);
        else close();
      } else if (!event.target.closest('.photo-lightbox__img, .photo-lightbox__caption')) {
        close(); /* click anywhere outside the photo, its caption and the buttons */
      }
    });

    dialog.addEventListener('keydown', function (event) {
      if (event.key === 'ArrowRight') { event.preventDefault(); step(1); }
      else if (event.key === 'ArrowLeft') { event.preventDefault(); step(-1); }
      else if (event.key === 'Escape') { event.preventDefault(); close(); }
      else if (SCROLL_KEYS.indexOf(event.key) !== -1) { event.preventDefault(); }
    });

    /* Wheel and single-finger drags must not scroll the page behind the dialog
       (two fingers are left alone so the photo can still be pinch-zoomed). */
    dialog.addEventListener('wheel', function (event) { event.preventDefault(); }, { passive: false });
    dialog.addEventListener('touchmove', function (event) {
      if (event.touches.length === 1) event.preventDefault();
    }, { passive: false });

    /* Escape would otherwise close the dialog instantly; route it through close(). */
    dialog.addEventListener('cancel', function (event) {
      event.preventDefault();
      close();
    });

    /* Horizontal swipe on touch screens. */
    var swipeStartX = null;
    dialog.addEventListener('pointerdown', function (event) {
      swipeStartX = event.pointerType === 'touch' ? event.clientX : null;
    });
    dialog.addEventListener('pointerup', function (event) {
      if (swipeStartX === null) return;
      var dx = event.clientX - swipeStartX;
      swipeStartX = null;
      if (Math.abs(dx) > 40) step(dx < 0 ? 1 : -1);
    });

    dialog.addEventListener('close', function () {
      closing = false;
      unlockScroll();
      cancelAnimations();
      img.classList.remove('is-hidden');
      img.removeAttribute('src');
      dialog.classList.remove('is-open');
      dialog.classList.remove('is-loading');
      items[current].focus({ preventScroll: true });
    });
  })();
</script>
