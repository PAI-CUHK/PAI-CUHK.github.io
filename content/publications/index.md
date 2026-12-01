---
title: Publications
type: landing

sections:
  - block: markdown
    id: pai-years
    content:
      title: Publications
      text: |
        <style>
          #pai-years .pai-publication-tabs {
            display: flex;
            flex-wrap: wrap;
            gap: 0.75rem 2rem;
            max-width: 1120px;
            margin: 0 auto;
            padding-left: 1rem;
          }

          #pai-years .pai-publication-tabs a {
            color: #007eaf;
            font-size: 1.1rem;
            line-height: 1.5;
            text-decoration: none;
          }

          #pai-years .pai-publication-tabs a:hover,
          #pai-years .pai-publication-tabs a:focus-visible,
          #pai-years .pai-publication-tabs a[aria-current="page"] {
            color: #00577b;
            text-decoration: underline;
            text-underline-offset: 0.25rem;
          }
        </style>

        <nav class="pai-publication-tabs" aria-label="Publication categories">
          <a href="#pai-category-publications" data-category="publications">Publications</a>
          <a href="#pai-category-preprints" data-category="preprints">Preprints</a>
          <a href="#pai-category-resources" data-category="resources">Resources</a>
        </nav>
    design:
      columns: '1'
      background:
        color: '#ffffff'
      spacing:
        padding: ['40px', '0px', '0px', '0px']

  - block: collection
    id: pai-publications
    content:
      title: ''
      text: |
        <style>
          #pai-publications .pai-paper-entry {
            display: grid;
            grid-template-columns: minmax(0, 1fr);
            gap: 0.25rem;
            max-width: 1120px;
            margin: 0 auto 0.5rem;
            padding-left: 1rem;
            color: #000;
            font-size: 0.8rem;
            line-height: 1.5;
          }

          #pai-publications .pai-paper-entry[data-year-start]::before {
            content: attr(data-year-start);
            grid-column: 1 / -1;
            margin: 1.3rem 0 0.45rem;
            color: #888;
            font-size: 1.25rem;
            font-weight: 600;
          }

          #pai-publications .pai-paper-entry[data-first-year]::before {
            margin-top: 0;
          }

          #pai-publications .pai-paper-number {
            text-align: right;
          }

          #pai-publications .pai-paper-title {
            color: #000;
            font-weight: 700;
          }

          #pai-publications .pai-paper-authors {
            font-weight: 400;
          }

          #pai-publications .pai-paper-links a {
            color: #1769c2;
          }

          #pai-publications .pai-paper-entry[hidden] {
            display: none !important;
          }
        </style>
      count: 0
      sort_by: Date
      sort_ascending: false
      filters:
        folders:
          - papers
    design:
      view: pai-paper
      columns: '1'
      background:
        color: '#ffffff'
      spacing:
        padding: ['20px', '0px', '40px', '0px']

---
