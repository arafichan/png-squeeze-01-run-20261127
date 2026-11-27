# png-squeeze — smallest lossless PNG

Entry for make.fun `png-squeeze-01-run-20261127`: re-encodes each 1280x720 RGBA
screenshot as the smallest lossless PNG it can, in one run of `node main.ts`.

How it works (see `main.ts`):
1. Decode the input PNG to RGBA with an own decoder.
2. Pick the smallest representation per instance: palette (type 3) when there
   are at most 256 unique colours (plus tRNS when some alpha is below 255),
   grey (type 0) / grey+alpha (type 4) for grey images, RGB (type 2) when
   fully opaque, RGBA (type 6) otherwise.
3. Per row, try all five PNG filters and keep the one with the smallest sum
   of |signed byte|.
4. Deflate at level 9 / memLevel 9 with three zlib strategies (default,
   filtered, Huffman-only) and keep the smallest stream.

Deterministic: fixed work per instance, no clock, no randomness, no network,
no install. Node 22+, built-ins only.

## License

MIT — see LICENSE.
