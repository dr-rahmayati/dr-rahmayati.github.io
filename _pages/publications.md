---
layout: page
permalink: /publikasi/
title: Publikasi
description: 27 artikel jurnal, 11 makalah prosiding, serta 12 buku dan book chapter.
nav: true
nav_order: 3
_styles: |
    ::highlight(search) { background-color: #e3ba8b; color: #10363f; }
---

Jumlah karya menurut CV per 18 November 2026. Google Scholar mencatat 1.639 sitasi, indeks-h 21, dan indeks-i10 26 per 21 Desember 2026. Daftar di bawah memuat karya pilihan.

<script src="{{ '/assets/js/bibsearch.js' | relative_url | bust_file_cache }}" type="module"></script>
<input type="text" id="bibsearch" spellcheck="false" autocomplete="off" class="search bibsearch-form-input" placeholder="Cari judul, penulis, atau tahun" aria-label="Cari publikasi">

<div class="publications">

{% bibliography %}

</div>
