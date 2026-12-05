# Loopix API

A JSON API for searching GIFs from multiple providers.

## Usage

The API is available at `https://loopix.yogeshkumarjamre1.workers.dev`.

### List providers

```http
GET https://loopix.yogeshkumarjamre1.workers.dev/api/v1/providers
```

### Search GIFs

```http
GET https://loopix.yogeshkumarjamre1.workers.dev/api/v1/search?q=cat&provider=all&page=1&limit=20
```

Example:

```bash
curl "https://loopix.yogeshkumarjamre1.workers.dev/api/v1/search?q=cat&provider=all&page=1&limit=20"
```

Search parameters:

| Parameter | Description |
| --- | --- |
| `q` or `query` | Search terms. Defaults to `trending`. |
| `provider` | `all`/`multi`, `giphy`, `tenor`, `photofunky`, `wifflegif`, `tumblr`, `porngifs`, `porngipfy`, or `pornogifsnet`. Defaults to `multi`. |
| `page` | Page number, starting at 1. Defaults to `1`. |
| `limit` | Maximum number of results. Defaults to `20`. |
| `adult` | Set to `true` or `1` to include adult-content providers. Defaults to disabled. |

Adult-content providers are excluded unless `adult=true` is explicitly supplied. Use the API and any returned content responsibly and follow applicable laws and provider terms.

## Support Development ❤️

If this API saves you time or helps your project, consider supporting its development.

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

## About the Source

This public repository contains API usage and support information only; the API implementation is maintained separately.

