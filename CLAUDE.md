# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pnpm dev      # dev server on localhost:4321
pnpm build    # production build to ./dist/
pnpm preview  # preview production build
```

## Architecture

Astro 5 static site with minimal template. File-based routing in `src/pages/` - each `.astro` or `.md` file becomes a route.

## Style

- Use lucide-react for icons (line icons only)
- Blog article titles/headers: use natural sentence case, not Title Case
- No emojis in blog content
- All blog articles must be SEO optimized
