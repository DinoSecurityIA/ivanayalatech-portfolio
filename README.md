# Ivan Ayala — IT Portfolio

Source repository for my professional IT portfolio, highlighting my experience in network administration, technical support, independent consulting, and infrastructure engineering.

**Live website:** [ivanayalatech.com](https://ivanayalatech.com)

## Technology Stack

- **Framework:** Astro, TypeScript, Tailwind CSS
- **Hosting:** Cloudflare Workers Static Assets
- **Source Control:** Git and GitHub
- **Deployment:** Automated Cloudflare Git integration
- **Content:** Markdown and MDX
- **Domain Management:** Cloudflare DNS and Porkbun

## Infrastructure

The website uses a static hosting architecture with automated builds and deployments.

Changes committed to the production branch trigger Cloudflare's build pipeline. Astro generates static assets, which Wrangler deploys to Cloudflare Workers.

The public website operates independently of my self-hosted homelab infrastructure.

## Featured Projects

- Virtualized Infrastructure, Storage & Disaster Recovery
- Network Infrastructure, Security & Remote Access
- Cloud Hosting, CI/CD & Automated Deployment

Each case study documents technical objectives, architecture, implementation, troubleshooting, validation, and lessons learned.

## Local Development

```bash
npm install
npm run dev
npm run build
```

## Attribution

Built using the open-source [Astro Sphere](https://github.com/markhorn-dev/astro-sphere) template by Mark Horn.

The original template is provided under the MIT License. See [LICENSE](LICENSE) for attribution and license terms.
