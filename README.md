# Tech Mould ERP

Manufacturing and operations **ERP web application** built with **SvelteKit**, **TypeScript**, **Drizzle ORM**, and **Lucide Svelte**, configured for PostgreSQL migrations and Vercel deployment.

**Live Deployment:** [https://tech-mould-erp.vercel.app](https://tech-mould-erp.vercel.app)

## Tech Stack

- SvelteKit & Svelte
- TypeScript
- Drizzle ORM & Drizzle Kit
- PostgreSQL
- Vite & Lucide Icons

## Project Structure

- `src/` — SvelteKit routes, server loaders/actions, and UI components
- `drizzle/` — SQL migration artifacts managed via `drizzle.config.ts`
- `static/` — Static public assets

## Getting Started

```bash
git clone https://github.com/krishna-tech1/tech-mould-erp.git
cd tech-mould-erp && cp .env.example .env
npm install && npm run migrate && npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
