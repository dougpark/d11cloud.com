# d11cloud.com

A Cloudflare Worker project serving d11cloud.com.

## Features

- Static HTML homepage
- CSS styling
- Built with TypeScript
- Deployed to Cloudflare Workers

## Development

### Prerequisites

- Node.js 18+ and npm
- Wrangler CLI (installed automatically via npm)
- Cloudflare account (for deployment)

### Setup

```bash
npm install
```

### Local Development

Run the development server:

```bash
npm run dev
```

The server will be available at `http://localhost:8787`

### Deployment

To deploy to Cloudflare Workers:

```bash
npm run deploy
```

**Note:** You need to configure your Cloudflare account first:
1. Run `wrangler login` to authenticate
2. Update `wrangler.toml` with your `account_id` and `zone_id`

## Project Structure

```
src/
  index.ts          # Main Worker handler
package.json        # Dependencies and scripts
wrangler.toml       # Cloudflare Workers configuration
tsconfig.json       # TypeScript configuration
```

## Endpoints

### GET / or /index.html

Returns the static HTML landing page.

## License

MIT
