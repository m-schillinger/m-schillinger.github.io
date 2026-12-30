---
layout: page
permalink: /publications/
title: publications
description: Journal articles and preprints, newest first.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2 class="mt-5">Journal articles</h2>

{% bibliography --query @article[abbr!=Preprint] %}

<h2 class="mt-5">Preprints</h2>

{% bibliography --query @article[abbr=Preprint] %}

</div>
