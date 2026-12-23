# Awesome-Jamstack-Static-Web-Hosting

# Awesome-Jamstack-Static-Web-Hosting

# Top JAMstack & Static Web Hosting Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Git-Driven Preview Deployments, Edge Static Serving, Self-Hosted PaaS Platforms, Static Site Generators & Serverless Edge Runtimes*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **JAMstack & Static Web Hosting**. These platforms build, optimize, and distribute static assets, Single Page Applications (SPAs), and hybrid SSR/ISR sites across global edge networks—featuring automatic Git push previews, instant cache invalidation, custom SSL/TLS certificates, edge middleware, and headless CMS/API integration.

**Examples** include Cloudflare Pages, Vercel, Netlify, GitHub Pages, AWS Amplify Hosting, Render, Surge.sh, Firebase Hosting, DigitalOcean App Platform, and Deno Deploy (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Vercel/Netlify PaaS alternatives (Coolify, Dokploy, CapRover, Dokku, CasaOS/Cosmos), ultra-fast static web servers (Caddy, NGINX, Static Web Server, Darkhttpd, Quark), open-source edge/serverless runtimes (Cloudflare `workerd`, Deno, Bun), and leading JAMstack frameworks (Astro, Hugo, Next.js, Eleventy, Docusaurus) — ideal for frontend developers, DevOps engineers, and self-hosters building zero-lock-in web infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Pages](https://cloudflare.com)**  
  Edge-native JAMstack hosting platform offering unlimited static bandwidth, Git-integrated preview deployments, and seamless Cloudflare Workers full-stack functions.

- **[Vercel](https://vercel.com)**  
  Frontend cloud platform built by the creators of Next.js providing instant Git previews, edge network caching, ISR/SSR compute, and real-time web analytics.

- **[Netlify](https://netlify.com)**  
  Pioneering JAMstack deployment and workflow platform uniting automated Git builds, atomic rollbacks, Edge Functions, form handling, and split testing.

- **[GitHub Pages](https://github.com)**  
  Free static site hosting integrated directly into GitHub repositories with automated GitHub Actions builds, custom domains, and automatic HTTPS.

- **[AWS Amplify Hosting](https://amazon.com)**  
  Fully managed CI/CD and static/SSR web hosting service backed by Amazon CloudFront with feature-branch previews and password-protected environments.

- **[Render](https://render.com)**  
  Unified cloud application platform offering free global CDN static site hosting alongside managed web services, background workers, and databases.

- **[Surge.sh](https://surge.sh)**  
  Developer-focused CLI static web publishing tool enabling single-command deployment of HTML, CSS, and JavaScript bundles to a global CDN.

- **[Firebase Hosting (Google)](https://google.com)**  
  Production-grade static and dynamic content hosting backed by Google's global CDN with atomic deploys, one-click rollbacks, and Cloud Functions rewrites.

- **[DigitalOcean App Platform](https://digitalocean.com)**  
  Managed PaaS offering free static site hosting with automatic GitHub/GitLab builds, global CDN distribution, and zero-config SSL certificates.

- **[Deno Deploy](https://deno.com)**  
  Globally distributed serverless JavaScript and TypeScript isolate runtime ideal for hosting ultra-low-latency JAMstack frontends and edge APIs.

## Open-Source GitHub Projects

- **[Coolify (`coollabsio/coolify`)](https://github.com)**  
  Apache-2.0 self-hostable Heroku/Netlify/Vercel alternative automating Git push deployments, pull-request preview environments, static sites, and Let's Encrypt SSL on any VPS.

- **[Dokploy (`Dokploy/dokploy`)](https://github.com)**  
  Apache-2.0 open-source PaaS built on Docker and Traefik enabling effortless deployment of static sites, Nixpacks builds, full-stack apps, and databases.

- **[Dokku (`dokku/dokku`)](https://github.com)**  
  MIT-licensed Docker-powered mini-Heroku PaaS supporting `git push` static and full-stack deployments, zero-downtime checks, and automated TLS certificates.

- **[CapRover (`caprover/caprover`)](https://github.com)**  
  Apache-2.0 scalable PaaS for static sites and web apps featuring a web GUI, CLI, NGINX reverse proxy, Docker Swarm clustering, and one-click app templates.

- **[Caddy (`caddyserver/caddy`)](https://github.com)**  
  Apache-2.0 modern Go web server and static file host featuring automatic HTTPS/TLS certificates, HTTP/3, Markdown rendering, and clean SPA routing fallbacks.

- **[Static Web Server (`static-web-server/static-web-server`)](https://github.com)**  
  MIT/Apache-2.0 blazingly fast, tiny (~2 MB) asynchronous Rust web server purpose-built for serving static assets and SPAs with Brotli/Zstd compression and HTTP/2.

- **[NGINX (`nginx/nginx`)](https://github.com)**  
  BSD-2-Clause industry-standard high-concurrency web server and static asset cache powering self-hosted JAMstack deployments worldwide.

- **[Cloudflare workerd (`cloudflare/workerd`)](https://github.com)**  
  Apache-2.0 open-source JavaScript/Wasm runtime powering Cloudflare Workers and Pages Functions, enabling local and self-hosted edge compute execution.

- **[Deno (`denoland/deno`)](https://github.com)**  
  MIT-licensed secure TypeScript and JavaScript runtime with built-in static file serving, Web Standard APIs, and self-hostable isolate execution.

- **[Astro (`withastro/astro`)](https://github.com)**  
  MIT-licensed content-driven web framework pioneering Islands Architecture to ship zero-JavaScript-by-default static and hybrid sites at maximum speed.

- **[Hugo (`gohugoio/hugo`)](https://github.com)**  
  Apache-2.0 ultra-fast static site generator written in Go capable of compiling thousands of Markdown pages into static HTML in milliseconds.

- **[Next.js (`vercel/next.js`)](https://github.com)**  
  MIT-licensed React framework supporting static site export (`output: 'export'`), Incremental Static Regeneration (ISR), and self-hosted Node/Docker deployments.

- **[Eleventy - 11ty (`11ty/eleventy`)](https://github.com)**  
  MIT-licensed simpler static site generator written in JavaScript transforming Markdown, Liquid, Nunjucks, and WebC templates into clean static HTML.

- **[Docusaurus (`facebook/docusaurus`)](https://github.com)**  
  MIT-licensed static site generator by Meta optimized for versioned technical documentation, blogs, and MDX interactive components.

- **[VitePress (`vuejs/vitepress`)](https://github.com)**  
  MIT-licensed Vite and Vue-powered static site generator designed for fast, minimalist documentation portals and technical sites.

- **[Woodpecker CI (`woodpecker-ci/woodpecker`)](https://github.com)**  
  Apache-2.0 lightweight, container-native CI/CD engine widely paired with Caddy/NGINX and MinIO/S3 to build automated Git-to-static preview pipelines.

- **[MinIO (`minio/minio`)](https://github.com)**  
  AGPL-3.0 high-performance S3-compatible object storage server used to store and serve atomic static site build artifacts behind reverse proxies and CDNs.

### Additional Strong Open-Source Options

- **[Nixpacks (`railwayapp/nixpacks`)](https://github.com)** for automatically detecting Node, Python, Go, or Rust repositories and building static/web OCI images without Dockerfiles.
- **[Pagefind (`CloudCannon/pagefind`)](https://github.com)** for a Rust-based static search library indexing large JAMstack sites into ultra-lightweight WASM search bundles with zero backend.
- **[Staticman (`eduardoboucas/staticman`)](https://github.com)** and **[Giscus (`giscus/giscus`)](https://github.com)** for adding user-generated comments and form submissions to static JAMstack sites via Git pull requests and Discussions.
- **[Decap CMS (`decaporg/decap-cms`)](https://github.com)** and **[TinaCMS (`tinacms/tinacms`)](https://github.com)** for Git-backed open-source headless content management systems tailored for static site workflows.
- **[Darkhttpd (`emikulic/darkhttpd`)](https://github.com)** for an ISC-licensed single-file C static web server ideal for ultra-minimal Docker scratch containers.

**Frameworks for building custom systems**: Combine **Coolify / Dokploy** (for Git-push build orchestration & PR previews) with **Astro / Hugo / Next.js** (for static site generation), **Static Web Server / Caddy** (for Brotli/HTTP3 asset delivery), **Pagefind** (for client-side search), and **Decap CMS** for a complete, zero-lock-in JAMstack hosting platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- JAMstack and static web hosting platforms serving public or authenticated applications must enforce HTTPS/TLS 1.3, Content Security Policy (CSP) headers, Subresource Integrity (SRI) for third-party scripts, and DDoS rate limiting.
