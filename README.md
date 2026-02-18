# BelEvent — Site vitrine

Site de présentation de la plateforme BelEvent, construit avec [Hugo](https://gohugo.io/).

## Prérequis

- Hugo Extended v0.128+ ([installation](https://gohugo.io/installation/))

## Développement local

```bash
hugo server -D
```

Le site est disponible sur `http://localhost:1313`.

## Build production

```bash
hugo --minify
```

Les fichiers sont générés dans `public/`.

## Structure

```
├── config/_default/     # Configuration Hugo + menus
├── content/             # Pages en Markdown
├── layouts/
│   ├── _default/        # Templates de base
│   ├── index.html       # Template home
│   └── partials/        # Header, footer, composants
├── assets/
│   ├── css/main.css     # Design system complet
│   ├── js/main.js       # Nav, animations
│   └── images/          # Logos
└── static/              # Fichiers statiques (favicon, etc.)
```

## Déploiement

Compatible Netlify, Vercel, Cloudflare Pages ou tout hébergement statique.

### Netlify

Ajouter un `netlify.toml` à la racine :

```toml
[build]
  command = "hugo --minify"
  publish = "public"

[build.environment]
  HUGO_VERSION = "0.139.0"

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Content-Security-Policy = "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; img-src 'self' data:;"
```

## Pages

- `/` — Accueil (hero, fonctionnalités, Leïa, tarifs, sécurité)
- `/mentions-legales/`
- `/politique-confidentialite/`
- `/cgu/`

### À venir

- `/fonctionnalites/prestataires/`
- `/fonctionnalites/clients/`
- `/leia/` — Page dédiée assistante IA
- `/tarifs/` — Page détaillée avec FAQ
- `/contact/`
- `/securite/`
