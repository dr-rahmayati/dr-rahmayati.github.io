---
title: ''
summary: ''
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      headings:
        about: Profil
        education: Pendidikan
        interests: Bidang minat
    design:
      name:
        size: md
      avatar:
        size: large
        shape: circle
  - block: collection
    id: publikasi
    content:
      title: Publikasi pilihan
      count: 4
      filters:
        folders:
          - publications
        featured_only: true
      archive:
        enable: true
        text: Lihat semua publikasi
        link: publikasi/
    design:
      view: citation
  - block: markdown
    id: kontak
    content:
      title: "Kontak"
      text: |-
        Program Studi Manajemen Bisnis Syariah  
        Universitas Muhammadiyah Sumatera Utara  
        Jl. Kapten Mukhtar Basri No. 3, Medan
    design:
      columns: '1'
---
