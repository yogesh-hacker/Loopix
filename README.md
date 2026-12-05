# Loopix GIF Search API

Loopix is a public JSON REST API for searching GIFs across multiple providers. Use one endpoint to search Giphy, Tenor, Tumblr, PhotoFunky, WiffleGif, and other GIF sources, select a provider, and paginate results.

[Live API](https://loopix.yogeshkumarjamre1.workers.dev) · [List providers](https://loopix.yogeshkumarjamre1.workers.dev/api/v1/providers)

## Features

- Search GIFs from multiple providers with one JSON API.
- Search all supported providers or choose a specific provider.
- Paginate results with `page` and `limit`.
- Adult-content providers are excluded by default and require an explicit opt-in.
- CORS is enabled for browser-based clients.
- Hosted on Cloudflare Workers.

## Quick start: JavaScript

The following example works in Node.js 18+ and modern browsers:

```js
const API_BASE_URL = "https://loopix.yogeshkumarjamre1.workers.dev";

async function searchGifs(query, {
  provider = "multi",
  page = 1,
  limit = 20,
  adult = false
} = {}) {
  const url = new URL("/api/v1/search", API_BASE_URL);
  url.searchParams.set("q", query);
  url.searchParams.set("provider", provider);
  url.searchParams.set("page", String(page));
  url.searchParams.set("limit", String(limit));

  if (adult) {
    url.searchParams.set("adult", "true");
  }

  const response = await fetch(url);
  const data = await response.json();

  if (!response.ok) {
    throw new Error(data.message || `Loopix API error: ${response.status}`);
  }

  return data;
}

async function main() {
  const data = await searchGifs("cat", {
    provider: "all",
    page: 1,
    limit: 12
  });

  console.log(data.results);
}

main().catch(console.error);
```

## API endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | API status and endpoint overview |
| `GET` | `/api/v1/providers` | List supported GIF providers |
| `GET` | `/api/v1/search` | Search GIFs |

### Search parameters

| Parameter | Description |
| --- | --- |
| `q` or `query` | Search terms. Defaults to `trending`. |
| `provider` | `multi`, `all`, or a provider key. Defaults to `multi`. |
| `page` | Page number starting at `1`. Defaults to `1`. |
| `limit` | Maximum requested results. Defaults to `20`. |
| `adult` | Set to `true` or `1` to include adult-content providers. Disabled by default. |

Example request:

```text
https://loopix.yogeshkumarjamre1.workers.dev/api/v1/search?q=cat&provider=all&page=1&limit=20
```

### Providers

The `multi` and `all` options search across eligible sources. Individual provider keys are:

| Provider | Key | Content |
| --- | --- | --- |
| Giphy | `giphy` | General |
| Tenor | `tenor` | General |
| PhotoFunky | `photofunky` | General |
| WiffleGif | `wifflegif` | General |
| Tumblr | `tumblr` | General |
| PornGifs | `porngifs` | Adult; requires `adult=true` |
| PornGipfy | `porngipfy` | Adult; requires `adult=true` |
| PornoGIFs.net | `pornogifsnet` | Adult; requires `adult=true` |

List providers at [`/api/v1/providers`](https://loopix.yogeshkumarjamre1.workers.dev/api/v1/providers).

### Response shape

Successful searches return JSON with query metadata and a `results` array:

```json
{
  "status": "success",
  "query": "cat",
  "provider": "multi",
  "page": 1,
  "limit": 20,
  "count": 1,
  "hasMore": false,
  "results": [
    {
      "id": "gif-id",
      "url": "https://example.com/cat.gif",
      "title": "Cat GIF",
      "provider": "Giphy",
      "isAdult": false
    }
  ]
}
```

Unknown providers return HTTP `400`. Requesting an adult provider without `adult=true` returns HTTP `403`.

## Usage and content

Adult-content sources are disabled unless explicitly enabled. Only use those sources if you are legally permitted to view such content. GIFs are served by third-party providers; their availability, terms, and content policies apply.

This API is intended for educational and development purposes. The public [Loopix repository](https://github.com/yogesh-hacker/Loopix) contains usage documentation; implementation source is maintained separately.

## Support Development ❤️

If Loopix saves you time or helps your project, consider supporting its development.

### Binance Pay

```text
992511662
```

### USDT (TRON / TRC20)

```text
TWUnCAxq8sGRpTfaP4XKQSL7ifAc6CxrTt
```

### USDC (Solana)

```text
HuSSSG4gwmAuamir45VteBiHYKpZwBjpV6Nr1VT3nDjz
```

For another payment method, contact me on Discord: `peerless_x`.
