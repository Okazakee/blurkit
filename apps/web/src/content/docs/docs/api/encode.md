---
title: encode()
description: Encode one image input into a BlurResult placeholder object.
kind: api
---

## Signature

Use `encode()` when one image should produce one placeholder result.

## Encode a local file

```ts
import { encode } from 'blurkit/node'

const result = await encode('./public/hero.jpg', {
  algorithm: 'blurhash',
  size: 32,
  outputFormat: 'png',
})
```

## Accepted input forms

```ts
encode(input: BlurKitInput, options?: BlurKitOptions): Promise<BlurResult>

type BlurKitInput = string | URL | File | Blob | ArrayBuffer | Uint8Array
```

- The runtime entrypoint determines which input forms are valid.
- `options` controls algorithm, target dimensions, output format, and optional cache.
- Returns a `BlurResult` with `dataURL`, `hash`, dimensions, algorithm, and `meta`.
- `BlurKitInput` is the shared superset: each runtime rejects the forms it cannot resolve (local paths in the browser, `Blob` on Cloudflare, and so on).
- `Uint8Array` input (including Node `Buffer`) is supported by every runtime that accepts raw bytes.
- `blurkit/wasm` accepts a remote URL, `URL`, `Blob`, `ArrayBuffer`, or `Uint8Array`, and decodes PNG/JPEG/WebP.
- `blurkit/deno` accepts local paths, a remote URL, `URL`, `Blob`, `ArrayBuffer`, or `Uint8Array`, with wasm-backed decode and canvas rendering.

## Errors

- Input support is runtime-specific.
- Remote URL input can fail from network or CORS constraints.

## Related

- [API: Options](/docs/api/options/)
- [API: Result](/docs/api/result/)
- [Node Runtime](/docs/runtimes/node/)
