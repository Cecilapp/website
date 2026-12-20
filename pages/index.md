---
title: Homepage
date: 2019-03-14
updated: 2026-11-14
blocks:
  features:
    - title: Fast & secure
      description: 'No database, no server-side code: static files are fast to serve and have a minimal attack surface.'
      icon: zap
      visible: true
    - title: Files only
      description: Your content is stored in flat [Markdown](/documentation/content/#markdown) files with [front matter](/documentation/content/#front-matter).
      icon: markdown
      visible: true
    - title: Customizable
      description: Powered by [Twig](/documentation/templates/), a flexible template engine, with [themes](/themes/) support.
      icon: paintbrush
      visible: true
    - title: Multiple generators
      description: Pagination, taxonomies, sitemap, RSS feeds, robots.txt and redirects are generated automatically.
      icon: hubot
      visible: true
    - title: Image optimization
      description: "[Responsive images](/documentation/content/#responsive) are generated automatically, converted to [WebP and AVIF](/documentation/content/#formats) and [compressed](/documentation/configuration/#assets-images) to reduce load time."
      icon: image
      visible: true
    - title: Multilingual
      description: "[Multilingual](/documentation/content/#multilingual) capabilities with content localization and template translation."
      icon: globe
      visible: true
    - title: SEO-friendly
      description: "[SEO helpers](/documentation/configuration/#metatags) generate meta tags, Open Graph, structured data and more."
      icon: search
      visible: true
    - title: No installation
      description: "[Download](/download/) a single file and run it with PHP."
      icon: desktop-download
      visible: true
    - title: Easy to deploy
      description: "Create and [deploy](/documentation/deploy/) a website in minutes, on Netlify, Vercel, statichost and more."
      icon: rocket
      visible: true
    - title: Open source
      description: "Cecil is licensed under EUPL-1.2: contribute to its development on [GitHub](https://github.com/Cecilapp/Cecil)."
      icon: mark-github
      visible: true
  desktop:
    hero: "New: Cecil Desktop, in beta"
    badge: Beta
    title: Cecil Desktop, the desktop app for Cecil
    description: "An important step for Cecil users: manage, write, build, preview and publish your sites from a native desktop app, without the terminal. Cecil is embedded: no PHP and no command line to install."
    points:
      - Markdown editor with live preview and front matter form
      - Builds, diagnostics and problems grouped in one window
      - Publishing to Netlify, Vercel, GitHub Pages, AWS S3 or your own server over SFTP
      - Git built in, to open a site from its repository and sync it
      - Writing mode, to hand a site to people who write its content
      - AI assistant (Pro), whose proposals are only written once you accept them
    beta: "The app is in beta testing: try it on your sites and send us your feedback."
    download:
      label: Download the beta
      url: https://desktop.cecil.app/#download
    learn_more:
      label: Discover Cecil Desktop
      url: https://desktop.cecil.app/
    image: images/cecil-desktop/sites-light.png
    image_dark: images/cecil-desktop/sites-dark.png
    video: videos/cecil-desktop/demo-light.mp4 # plays over the screenshot, which stays the fallback (loading, reduced motion)
    video_dark: videos/cecil-desktop/demo-dark.mp4
    alt: Cecil Desktop listing the sites, with the state of their last build and publication
    visible: true
  services:
    - id: markdown
      title: Intuitive writing experience
      description: "Write your content in plain Markdown, a lightweight syntax that’s easy to learn, easy to read and version-friendly."
      path: documentation/content/#markdown
      image: images/cecil-markdown-content.svg
      shadow: false
      visible: true
    - id: twig
      title: Flexible templating
      description: "Powered by Twig, Cecil’s templates let you build any kind of website: blog, portfolio, documentation, e-commerce…"
      path: documentation/templates
      image: images/cecil-twig-template.svg
      shadow: false
      visible: true
    - id: responsive
      title: Automatic responsive images
      description: "Cecil automatically generates responsive images in multiple sizes and modern formats (WebP, AVIF) to speed up loading on every device."
      path: how-to/markdown-performance-images/
      image: images/cecil-responsive-images.svg
      shadow: false
      visible: true
    - id: seo
      title: SEO made easy
      description: "Cecil helps you improve your SEO by generating meta tags, Open Graph and X (Twitter) cards, and structured data automatically."
      path: documentation/configuration/#metatags
      image: images/cecil-seo.svg
      shadow: false
      visible: true
    - id: starter-kits
      title: Ready-to-use starter kits
      description: "Cecil provides ready-to-use starter kits to get your website up and running quickly."
      path: starter-kits/
      image: images/starter-kits.png
      shadow: false
      visible: true
  sponsors:
    - title: Aperture Lab
      logo: /images/logos/aperture-lab.png
      logo_dark: /images/logos/aperture-lab.png
      url: https://aperturelab.fr
      visible: true
    - title: studio cecillie
      logo: /images/logos/cecillie.png
      logo_dark: /images/logos/cecillie-dark.png
      url: https://studio.cecillie.fr
      visible: true
    - title: Netlify
      logo: /images/logos/netlify.png
      logo_dark: /images/logos/netlify-dark.png
      url: https://www.netlify.com
      visible: true
    - title: Vercel
      logo: /images/logos/vercel.png
      logo_dark: /images/logos/vercel-dark.png
      url: https://vercel.com/?utm_source=cecil&utm_campaign=oss
      visible: false
pagination:
  enabled: false
pagesfrom: news
serviceworker:
  precache: false
---
