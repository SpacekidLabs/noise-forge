# Noise Forge

A browser playground for digital audio degradation: crush any audio file through bit reduction, buffer truncation, decimation and clipping, then export the result as WAV.

**Open it:** https://noiseforge.spacekidlabs.com

Part of [SPACEKID LABS](https://spacekidlabs.com).

## Features

- Real-time buffer decimation
- Multi-stage digital clipping
- Lo-fi texture forging
- Load your own audio, export WAV

## What is in this repo

`site/` is the built app exactly as it was deployed (one HTML file and a minified JavaScript bundle). It runs fully in the browser with the Web Audio API; nothing is uploaded anywhere. The original TypeScript/React source is not included.

## Hosting

Cloudflare Workers static assets (`wrangler.jsonc`). Every push to `main` deploys through Cloudflare Workers Builds. To deploy by hand: `npx wrangler deploy`. To run locally: `npx wrangler dev`, or serve `site/` with any static file server.
