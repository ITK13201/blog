# Blog

Personal blog built with [Hugo](https://gohugo.io/) and [Blowfish](https://blowfish.page/) theme.

## Requirements

- Hugo extended v0.157.0+
- Go 1.26+

## Getting Started

```bash
# Install dependencies
go mod tidy

# Start local development server
hugo server -D

# Build for production
hugo --minify
```

## Deployment

Deployed to [Cloudflare Pages](https://pages.cloudflare.com/) automatically on push to `main`.

| Setting | Value |
|---------|-------|
| Build command | `hugo --minify` |
| Output directory | `public` |
| `HUGO_VERSION` | `0.157.0` |
| `HUGO_ENV` | `production` |

> **Note:** `HUGO_ENV=production` を設定しないと Google Analytics タグが出力されません。
