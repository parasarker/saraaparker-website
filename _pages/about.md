---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I'm a PhD student in Ecology, Behavior & Evolution at Boston University in Dr. Lynette Strickland's Cassidine Ecology and Evolutionary Genomics Lab. I study the genomic, developmental, and behavioral mechanisms that generate color and pattern diversity in tortoise beetles, combining fieldwork, genomics, and quantitative analysis.

Beyond my doctorate, I hope to lead an independent research program investigating nature's most extravagant and conspicuous phenotypes, from vivid color to the dazzling diversity of sex and courtship across invertebrates, while empowering mentees and collaborators to ask bold, unorthodox questions of their own.

<div class="sp-gallery">
  <a href="{{ site.baseurl }}/images/gallery/beetles-mating.jpg" data-caption="A mating pair of tortoise beetles. Photo by Zuzu Jansen."><img src="{{ site.baseurl }}/images/gallery/beetles-mating-thumb.jpg" alt="A mating pair of metallic gold tortoise beetles on a leaf" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/field-collecting.jpg" data-caption="Collecting beetles in the field. Photo by Zuzu Jansen."><img src="{{ site.baseurl }}/images/gallery/field-collecting-thumb.jpg" alt="Sara crouching in tall greenery collecting beetles into a tube" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/outreach.jpg" data-caption="Sharing beetles with young naturalists. Photo by Zuzu Jansen."><img src="{{ site.baseurl }}/images/gallery/outreach-thumb.jpg" alt="Sara showing a beetle to kids holding clipboards" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/field-selfie.jpg" data-caption="Morning at a field site. Photo by Sara A. Parker."><img src="{{ site.baseurl }}/images/gallery/field-selfie-thumb.jpg" alt="Sara smiling at a sunny field site holding a collection tube" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/beetles-on-leaf.jpg" data-caption="Tortoise beetles on their host plant. Photo by Sara A. Parker."><img src="{{ site.baseurl }}/images/gallery/beetles-on-leaf-thumb.jpg" alt="Black and gold tortoise beetles on a leaf full of feeding holes" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/dissecting.jpg" data-caption="Dissecting under the microscope. Photo by Zoe Nelson-Barkan."><img src="{{ site.baseurl }}/images/gallery/dissecting-thumb.jpg" alt="Gloved hands dissecting a specimen under a microscope" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/imaging.jpg" data-caption="Imaging a beetle. Photo by Zoe Nelson-Barkan."><img src="{{ site.baseurl }}/images/gallery/imaging-thumb.jpg" alt="Sara pointing at a beetle image on a computer screen beside a microscope" loading="lazy"></a>
  <a href="{{ site.baseurl }}/images/gallery/bench.jpg" data-caption="At the lab bench. Photo by Zoe Nelson-Barkan."><img src="{{ site.baseurl }}/images/gallery/bench-thumb.jpg" alt="Sara pipetting at a lab bench wearing pink headphones" loading="lazy"></a>
</div>

<div class="sp-lightbox" hidden><figure><img alt=""><figcaption></figcaption></figure></div>

<script>
(function () {
  var box = document.querySelector('.sp-lightbox'), img = box.querySelector('img'), cap = box.querySelector('figcaption');
  document.querySelectorAll('.sp-gallery a').forEach(function (a) {
    a.addEventListener('click', function (e) {
      e.preventDefault(); img.src = a.href; img.alt = a.querySelector('img').alt; cap.textContent = a.dataset.caption; box.hidden = false;
    });
  });
  box.addEventListener('click', function () { box.hidden = true; });
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') box.hidden = true; });
})();
</script>
