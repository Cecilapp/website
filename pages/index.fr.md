---
title: Accueil
date: 2021-11-01
updated: 2026-11-14
blocks:
  features:
    - title: Rapide & sécurisé
      description: 'Pas de base de données, pas de code côté serveur : les fichiers statiques sont rapides à servir et offrent une surface d’attaque minimale.'
      icon: zap
      visible: true
    - title: Uniquement des fichiers
      description: Votre contenu est stocké dans des fichiers plats au format [Markdown](/documentation/content/#markdown), avec un [front matter](/documentation/content/#front-matter).
      icon: markdown
      visible: true
    - title: Personnalisable
      description: Propulsé par [Twig](/documentation/templates/), un moteur de template flexible, avec prise en charge des [thèmes](/fr/themes/).
      icon: paintbrush
      visible: true
    - title: Générateurs multiples
      description: Pagination, taxonomies, sitemap, flux RSS, robots.txt et redirections sont générés automatiquement.
      icon: hubot
      visible: true
    - title: Optimisation des images
      description: "Les [images adaptatives](/documentation/content/#responsive) sont générées automatiquement, converties en [WebP et AVIF](/documentation/content/#formats) et [compressées](/documentation/configuration/#assets-images) afin de réduire le temps de chargement."
      icon: image
      visible: true
    - title: Multilingue
      description: "Capacités [multilingues](/documentation/content/#multilingual) avec localisation des contenus et traduction des templates."
      icon: globe
      visible: true
    - title: Orienté SEO
      description: "Des [aides au SEO](/documentation/configuration/#metatags) génèrent les méta-éléments, Open Graph, les données structurées et plus encore."
      icon: search
      visible: true
    - title: Pas d’installation
      description: "[Téléchargez](/fr/telecharger/) un seul fichier et exécutez-le avec PHP."
      icon: desktop-download
      visible: true
    - title: Facile à déployer
      description: "Créez et [déployez](/documentation/deploy/) un site web en quelques minutes, sur Netlify, Vercel, statichost et plus encore."
      icon: rocket
      visible: true
    - title: Open source
      description: "Cecil est distribué sous licence EUPL-1.2 : contribuez à son développement sur [GitHub](https://github.com/Cecilapp/Cecil)."
      icon: mark-github
      visible: true
  desktop:
    hero: "Nouveau : Cecil Desktop, en bêta"
    badge: Bêta
    title: Cecil Desktop, l’application desktop pour Cecil
    description: "Une étape importante pour les utilisateurs de Cecil : gérez, rédigez, buildez, prévisualisez et publiez vos sites depuis une application desktop native, sans terminal. Cecil est embarqué : ni PHP, ni ligne de commande à installer."
    points:
      - Éditeur Markdown avec aperçu en direct et formulaire de front matter
      - Builds, diagnostics et problèmes regroupés dans une seule fenêtre
      - Publication sur Netlify, Vercel, GitHub Pages, AWS S3 ou votre propre serveur en SFTP
      - Git intégré, pour ouvrir un site depuis son dépôt et le synchroniser
      - Mode Rédaction, pour confier un site à celles et ceux qui en écrivent le contenu
      - Assistant IA (Pro), dont les propositions ne sont écrites qu’après votre accord
    beta: "L’application est en cours de bêta-test : essayez-la sur vos sites et envoyez-nous vos retours."
    download:
      label: Télécharger la bêta
      url: https://desktop.cecil.app/fr/#download
    learn_more:
      label: Découvrir Cecil Desktop
      url: https://desktop.cecil.app/fr/
    image: images/cecil-desktop/sites-light.png
    image_dark: images/cecil-desktop/sites-dark.png
    video: videos/cecil-desktop/demo-light.mp4 # joue par-dessus la capture, qui reste en repli (chargement, animations réduites)
    video_dark: videos/cecil-desktop/demo-dark.mp4
    alt: Cecil Desktop listant les sites, avec l’état de leur dernier build et de leur publication
    visible: true
  services:
    - id: markdown
      title: Expérience d’écriture intuitive
      description: "Écrivez votre contenu en Markdown, une syntaxe légère facile à apprendre, facile à lire et adaptée au versionnage."
      path: documentation/content/#markdown
      image: images/cecil-markdown-content-fr.svg
      shadow: false
      visible: true
    - id: twig
      title: Templates flexibles
      description: "Propulsés par Twig, les templates de Cecil vous permettent de créer tout type de site web : blog, portfolio, documentation, e-commerce…"
      path: documentation/templates
      image: images/cecil-twig-template-fr.svg
      shadow: false
      visible: true
    - id: responsive
      title: Images adaptatives automatiques
      description: "Cecil génère automatiquement des images adaptatives en plusieurs tailles et dans des formats modernes (WebP, AVIF) afin d’accélérer le chargement sur tous les appareils."
      path: fr/comment-faire/markdown-performance-images/
      image: images/cecil-responsive-images.svg
      shadow: false
      visible: true
    - id: seo
      title: SEO simplifié
      description: "Cecil vous aide à améliorer votre SEO en générant automatiquement les méta-éléments, les cartes Open Graph et X (Twitter), ainsi que les données structurées."
      path: documentation/configuration/#metatags
      image: images/cecil-seo-fr.svg
      shadow: false
      visible: true
    - id: kits-de-demarrage
      title: Kits de démarrage prêts à l’emploi
      description: "Cecil fournit des kits de démarrage prêts à l’emploi pour mettre votre site web en ligne rapidement."
      path: fr/kits-de-demarrage/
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
pagesfrom: fr/news
---
