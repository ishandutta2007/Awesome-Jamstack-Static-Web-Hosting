![Awesome JAMstack & Static Web Hosting](assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Jamstack-Static-Web-Hosting

## 🌐 Top JAMstack & Static Web Hosting Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Git-Driven Preview Deployments, Edge Static Serving, Self-Hosted PaaS Platforms, Static Site Generators & Serverless Edge Runtimes*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **JAMstack & Static Web Hosting**. These platforms build, optimize, and distribute static assets, Single Page Applications (SPAs), and hybrid SSR/ISR sites across global edge networks—featuring automatic Git push previews, instant cache invalidation, custom SSL/TLS certificates, edge middleware, and headless CMS/API integration.



**Examples** include Cloudflare Pages, Vercel, Netlify, GitHub Pages, AWS Amplify Hosting, Render, Surge.sh, Firebase Hosting, DigitalOcean App Platform, and Deno Deploy (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Vercel/Netlify PaaS alternatives (Coolify, Dokploy, CapRover, Dokku, CasaOS/Cosmos), ultra-fast static web servers (Caddy, NGINX, Static Web Server, Darkhttpd, Quark), open-source edge/serverless runtimes (Cloudflare `workerd`, Deno, Bun), and leading JAMstack frameworks (Astro, Hugo, Next.js, Eleventy, Docusaurus) — ideal for frontend developers, DevOps engineers, and self-hosters building zero-lock-in web infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global static web hosting and JAMstack ecosystem is estimated at **$12B–$15B+** in annual cloud/CDN and frontend infrastructure spend, growing rapidly alongside edge computing and AI-assisted web development. The market is **moderately concentrated** at the top—dominated by hyperscalers and edge-native leaders (Cloudflare, AWS, Google, Microsoft, Vercel, Netlify)—while remaining **fragmented** across specialized self-hosted PaaS and developer-focused open-source alternatives.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Paid Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| --- | --- | --- | --- | --- |
| **[GitHub Pages](https://github.com)** | Free static site hosting integrated directly into GitHub repositories with automated GitHub Actions builds, custom domains, and automatic HTTPS. | $4/user/month (GitHub Pro, enables private repo Pages) | Free forever (public repos): 1 GB max site size, 100 GB/month soft bandwidth limit, 10 builds/hour | ~$3T+ market cap (Microsoft); GitHub ~$2B+ ARR |
| **[AWS Amplify Hosting](https://amazon.com)** | Fully managed CI/CD and static/SSR web hosting service backed by Amazon CloudFront with feature-branch previews and password-protected environments. | $0.01/build min, $0.023/GB storage, $0.15/GB served | 12-month free tier: 1,000 build mins/mo, 5 GB storage, 15 GB/mo served, 500k SSR reqs/mo; Basic $0 plan: 25 apps, 2 backends (pauses after 7 days idle) | ~$2T+ market cap (Amazon); AWS ~$100B+ revenue |
| **[Firebase Hosting (Google)](https://google.com)** | Production-grade static and dynamic content hosting backed by Google's global CDN with atomic deploys, one-click rollbacks, and Cloud Functions rewrites. | $0.026/GB storage & $0.15/GB transfer over free quota (Blaze) | Free forever (Spark): 10 GB storage, 10 GB/month data transfer, free SSL & custom domain | ~$2T+ market cap (Alphabet); Google Cloud ~$40B+ revenue |
| **[Cloudflare Pages](https://cloudflare.com)** | Edge-native JAMstack hosting platform offering unlimited static bandwidth, Git-integrated preview deployments, and seamless Cloudflare Workers full-stack functions. | $5/month (Workers Paid for higher Functions limits) | Free forever: Unlimited static bandwidth & requests, 500 builds/mo, 1 concurrent build, 100k Workers reqs/day | ~$125B+ market cap; ~$2.96B est. 2026 revenue |
| **[DigitalOcean App Platform](https://digitalocean.com)** | Managed PaaS offering free static site hosting with automatic GitHub/GitLab builds, global CDN distribution, and zero-config SSL certificates. | $3/month per extra static site ($5/month for dynamic apps) | Free forever: Up to 3 static site apps, 1 GiB outbound transfer/mo per app | ~$9B+ market cap; ~$1.10B TTM revenue |
| **[Vercel](https://vercel.com)** | Frontend cloud platform built by the creators of Next.js providing instant Git previews, edge network caching, ISR/SSR compute, and real-time web analytics. | $20/month per deploying seat (includes $20 usage credit, 1 TB transfer) | Free forever (Hobby, non-commercial): 100 GB/mo bandwidth, 1M CDN & function reqs/mo, 100 deploys/day | $9.3B valuation (Sept 2025); $500M+ ARR |
| **[Netlify](https://netlify.com)** | Pioneering JAMstack deployment and workflow platform uniting automated Git builds, atomic rollbacks, Edge Functions, form handling, and split testing. | $20/month (Pro: 3,000 credits/mo, unlimited seats, 3+ concurrent builds) | Free forever: 300 credits/mo (~15 GB bandwidth or ~20 prod deploys), 1 concurrent build | $2.0B valuation (Series D); ~$130M ARR |
| **[Render](https://render.com)** | Unified cloud application platform offering free global CDN static site hosting alongside managed web services, background workers, and databases. | $0.15/GB bandwidth overage; $0.25/mo per extra custom domain | Free forever (Hobby): 5 GB/mo outbound bandwidth, 500 build mins/mo, 2 custom domains, 25 services | $1.5B valuation (Feb 2026); ~$27M ARR |
| **[Deno Deploy](https://deno.com)** | Globally distributed serverless JavaScript and TypeScript isolate runtime ideal for hosting ultra-low-latency JAMstack frontends and edge APIs. | $20/month (Pro: 5M reqs/mo, 200 GiB egress, 50 CPU hrs) | Free forever: 1M requests/mo, 20 GiB/mo egress, 10 CPU hrs/mo, 5 custom domains | ~$84M valuation (Series A); ~$3.4M est. ARR |
| **[Surge.sh](https://surge.sh)** | Developer-focused CLI static web publishing tool enabling single-command deployment of HTML, CSS, and JavaScript bundles to a global CDN. | $30/month (Pro: password protection, redirects/rewrites) | Free forever: Unlimited projects & custom domains, 450 MB & 10,100 files max per project | Private / Bootstrapped (<$5M est. revenue) |



## 🛠️ Open-Source GitHub Projects

- **[Next.js (`vercel/next.js`)](https://github.com/vercel/next.js)** <a href="https://github.com/vercel/next.js/stargazers"><img src="https://img.shields.io/github/stars/vercel/next.js?style=social&color=white" alt="GitHub_Stars" /></a>  
  MIT-licensed React framework supporting static site generation (SSG), incremental static regeneration (ISR), and hybrid edge/SSR deployments.

- **[Hugo (`gohugoio/hugo`)](https://github.com/gohugoio/hugo)** <a href="https://github.com/gohugoio/hugo/stargazers"><img src="https://img.shields.io/github/stars/gohugoio/hugo?style=social&color=white" alt="GitHub_Stars" /></a>  
  Apache-2.0 ultra-fast static site generator written in Go, capable of building thousands of pages in milliseconds.

- **[Caddy (`caddyserver/caddy`)](https://github.com/caddyserver/caddy)** <a href="https://github.com/caddyserver/caddy/stargazers"><img src="https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white" alt="GitHub_Stars" /></a>  
  Apache-2.0 modern Go web server and static file host featuring automatic HTTPS/TLS certificates, HTTP/3, Markdown rendering, and clean SPA routing fallbacks.

- **[Coolify (`coollabsio/coolify`)](https://github.com/coollabsio/coolify)** <a href="https://github.com/coollabsio/coolify/stargazers"><img src="https://img.shields.io/github/stars/coollabsio/coolify?style=social&color=white" alt="GitHub_Stars" /></a>  
  Apache-2.0 self-hostable Heroku/Netlify/Vercel alternative automating Git push deployments, pull-request preview environments, static sites, and Let's Encrypt SSL on any VPS.

- **[Astro (`withastro/astro`)](https://github.com/withastro/astro)** <a href="https://github.com/withastro/astro/stargazers"><img src="https://img.shields.io/github/stars/withastro/astro?style=social&color=white" alt="GitHub_Stars" /></a>  
  MIT-licensed web framework for content-driven websites featuring zero-JS-by-default islands architecture and seamless static/SSR adapters.

- **[Dokploy (`Dokploy/dokploy`)](https://github.com/Dokploy/dokploy)** <a href="https://github.com/Dokploy/dokploy/stargazers"><img src="https://img.shields.io/github/stars/Dokploy/dokploy?style=social&color=white" alt="GitHub_Stars" /></a>  
  Apache-2.0 open-source PaaS built on Docker and Traefik enabling effortless deployment of static sites, Nixpacks builds, full-stack apps, and databases.

- **[NGINX (`nginx/nginx`)](https://github.com/nginx/nginx)** <a href="https://github.com/nginx/nginx/stargazers"><img src="https://img.shields.io/github/stars/nginx/nginx?style=social&color=white" alt="GitHub_Stars" /></a>  
  BSD-2-Clause industry-standard high-concurrency web server and static asset cache powering self-hosted JAMstack deployments worldwide.

- **[Dokku (`dokku/dokku`)](https://github.com/dokku/dokku)** <a href="https://github.com/dokku/dokku/stargazers"><img src="https://img.shields.io/github/stars/dokku/dokku?style=social&color=white" alt="GitHub_Stars" /></a>  
  MIT-licensed Docker-powered mini-Heroku PaaS supporting `git push` static and full-stack deployments, zero-downtime checks, and automated TLS certificates.

- **[CapRover (`caprover/caprover`)](https://github.com/caprover/caprover)** <a href="https://github.com/caprover/caprover/stargazers"><img src="https://img.shields.io/github/stars/caprover/caprover?style=social&color=white" alt="GitHub_Stars" /></a>  
  Apache-2.0 scalable PaaS for static sites and web apps featuring a web GUI, CLI, NGINX reverse proxy, Docker Swarm clustering, and one-click app templates.

- **[Cloudflare workerd (`cloudflare/workerd`)](https://github.com/cloudflare/workerd)** <a href="https://github.com/cloudflare/workerd/stargazers"><img src="https://img.shields.io/github/stars/cloudflare/workerd?style=social&color=white" alt="GitHub_Stars" /></a>  
  Apache-2.0 open-source JavaScript/Wasm runtime powering Cloudflare Workers and Pages Functions, enabling local and self-hosted edge compute execution.

- **[Static Web Server (`static-web-server/static-web-server`)](https://github.com/static-web-server/static-web-server)** <a href="https://github.com/static-web-server/static-web-server/stargazers"><img src="https://img.shields.io/github/stars/static-web-server/static-web-server?style=social&color=white" alt="GitHub_Stars" /></a>  
  MIT/Apache-2.0 blazingly fast, tiny (~2 MB) asynchronous Rust web server purpose-built for serving static assets and SPAs with Brotli/Zstd compression and HTTP/2.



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



## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Jamstack-Static-Web-Hosting&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Jamstack-Static-Web-Hosting&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Jamstack-Static-Web-Hosting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Jamstack-Static-Web-Hosting&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Jamstack-Static-Web-Hosting**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new platforms or updates
- 📢 **Sharing** it with your developer community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- JAMstack and static web hosting platforms serving public or authenticated applications must enforce HTTPS/TLS 1.3, Content Security Policy (CSP) headers, Subresource Integrity (SRI) for third-party scripts, and DDoS rate limiting.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Jamstack-Static-Web-Hosting&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Jamstack-Static-Web-Hosting_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Jamstack-Static-Web-Hosting_growth.svg">
  </picture>
</a>
