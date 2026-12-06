---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
seo_title: "Sara A. Parker | PhD Student in Ecology, Behavior & Evolution"
description: "Sara A. Parker is a PhD student at Boston University studying the genomics, development, and behavior behind color diversity in tortoise beetles."
---

I'm a PhD student in Ecology, Behavior & Evolution at Boston University in Dr. Lynette Strickland's Cassidine Ecology and Evolutionary Genomics Lab. I study the genomic, developmental, and behavioral mechanisms that generate color and pattern diversity in tortoise beetles, combining fieldwork, genomics, and quantitative analysis.

Beyond my doctorate, I hope to lead an independent research program investigating nature's most extravagant and conspicuous phenotypes, from vivid color to the dazzling diversity of sex and courtship across invertebrates, while empowering mentees and collaborators to ask bold questions of their own.

<div class="sp-gallery">
  <a href="{{ site.baseurl }}/images/gallery/field-collecting.jpg" data-caption="Collecting beetles at the Arnold Arboretum. Photo by Zuzu Jansen."><img src="{{ site.baseurl }}/images/gallery/field-collecting-thumb.jpg" alt="Sara crouching in tall greenery collecting beetles into a tube" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/bench.jpg" data-caption="At the lab bench. Photo by Zoe Nelson-Barkan."><img src="{{ site.baseurl }}/images/gallery/bench-thumb.jpg" alt="Sara pipetting at a lab bench wearing pink headphones" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/beetles-mating.jpg" data-caption="A mating pair of golden tortoise beetles, <i>Charidotella sexpunctata</i>, at the Arnold Arboretum. Photo by Zuzu Jansen."><img src="{{ site.baseurl }}/images/gallery/beetles-mating-thumb.jpg" alt="A mating pair of golden tortoise beetles, Charidotella sexpunctata, on a leaf" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/field-selfie.jpg" data-caption="Morning at a field site. Photo by Sara A. Parker."><img src="{{ site.baseurl }}/images/gallery/field-selfie-thumb.jpg" alt="Sara smiling at a sunny field site holding a collection tube" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/imaging.jpg" data-caption="Imaging a beetle. Photo by Zoe Nelson-Barkan."><img src="{{ site.baseurl }}/images/gallery/imaging-thumb.jpg" alt="Sara pointing at a beetle image on a computer screen beside a microscope" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/beetles-on-leaf.jpg" data-caption="Mottled tortoise beetles, <i>Deloyala guttata</i>, on their host plant. Photo by Sara A. Parker."><img src="{{ site.baseurl }}/images/gallery/beetles-on-leaf-thumb.jpg" alt="Mottled tortoise beetles, Deloyala guttata, on a leaf full of feeding holes" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/outreach.jpg" data-caption="Sharing beetles with young naturalists at the Arnold Arboretum. Photo by Zuzu Jansen."><img src="{{ site.baseurl }}/images/gallery/outreach-thumb.jpg" alt="Sara showing a beetle to kids holding clipboards" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/dissecting.jpg" data-caption="Dissecting under the microscope. Photo by Zoe Nelson-Barkan."><img src="{{ site.baseurl }}/images/gallery/dissecting-thumb.jpg" alt="Gloved hands dissecting a specimen under a microscope" loading="lazy"></a>
</div>

<div class="sp-lightbox" hidden>
  <button class="sp-lb-btn sp-lb-close" type="button" aria-label="Close">×</button>
  <button class="sp-lb-btn sp-lb-prev" type="button" aria-label="Previous photo">‹</button>
  <figure><img alt=""><figcaption></figcaption></figure>
  <button class="sp-lb-btn sp-lb-next" type="button" aria-label="Next photo">›</button>
</div>

<script>
(function () {
  var box = document.querySelector('.sp-lightbox'), img = box.querySelector('img'), cap = box.querySelector('figcaption');
  var links = Array.prototype.slice.call(document.querySelectorAll('.sp-gallery a')), i = 0;
  function show(n) {
    i = (n + links.length) % links.length; var a = links[i];
    img.src = a.href; img.alt = a.querySelector('img').alt;
    cap.innerHTML = a.dataset.caption + ' (' + (i + 1) + ' / ' + links.length + ')';
    box.hidden = false;
  }
  links.forEach(function (a, n) { a.addEventListener('click', function (e) { e.preventDefault(); show(n); }); });
  box.querySelector('.sp-lb-prev').addEventListener('click', function (e) { e.stopPropagation(); show(i - 1); });
  box.querySelector('.sp-lb-next').addEventListener('click', function (e) { e.stopPropagation(); show(i + 1); });
  box.querySelector('.sp-lb-close').addEventListener('click', function () { box.hidden = true; });
  box.addEventListener('click', function (e) { if (e.target === box) box.hidden = true; });
  document.addEventListener('keydown', function (e) {
    if (box.hidden) return;
    if (e.key === 'Escape') box.hidden = true;
    if (e.key === 'ArrowLeft') show(i - 1);
    if (e.key === 'ArrowRight') show(i + 1);
  });
  var x0 = null;
  box.addEventListener('touchstart', function (e) { x0 = e.touches[0].clientX; }, { passive: true });
  box.addEventListener('touchend', function (e) {
    if (x0 === null) return; var dx = e.changedTouches[0].clientX - x0; x0 = null;
    if (Math.abs(dx) > 40) show(i + (dx < 0 ? 1 : -1));
  });
})();
</script>
