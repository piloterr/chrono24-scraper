<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Chrono24 Scraper API by Piloterr – scrape Chrono24 data as JSON" width="100%"></a>
</p>

# Chrono24 Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Chrono24 Scraper API** lets you extract public data from Chrono24 as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Chrono24 Product API** — Chrono24 listing API: read a Chrono24 watch listing from its URL, with brand, model, reference, price, currency, case, movement and location.
- **Chrono24 Search API** — Search Chrono24 listings by keyword and watch filters.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Chrono24 Product API](#chrono24-product-api) | `/v2/chrono24/product` | 100 | Chrono24 listing API |
| [Chrono24 Search API](#chrono24-search-api) | `/v2/chrono24/search` | 300 | Search Chrono24 listings by keyword and watch filters. |

## Table of contents

- [How it works](#how-it-works)
- [Chrono24 Product API](#chrono24-product-api)
- [Chrono24 Search API](#chrono24-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Chrono24 Product API

Chrono24 listing API: read a Chrono24 watch listing from its URL, with brand, model, reference, price, currency, case, movement and location.

`GET | POST https://api.piloterr.com/v2/chrono24/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Chrono24 listing URL containing --id. |
| `return_page_source` | boolean | — | Return the rendered HTML instead of the parsed listing. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/chrono24/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.chrono24.com/rolex/submariner--id49860660.htm",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type Chrono24Product = {
  id?: string;
  sku?: string;
  name?: string;
  brand?: string;
  model?: string;
  price?: number;
  currency?: string;
  in_stock?: boolean;
  case_diameter?: string;
  case_material?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.chrono24.com/rolex/submariner--id49860660.htm",
});

const response = await fetch(`https://api.piloterr.com/v2/chrono24/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as Chrono24Product;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/chrono24/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.chrono24.com/rolex/submariner--id49860660.htm"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "49860660",
  "sku": "16613",
  "name": "Rolex Submariner Date",
  "brand": "Rolex",
  "model": "Submariner Date",
  "price": 12432,
  "currency": "USD",
  "in_stock": true,
  "case_diameter": "40 mm",
  "case_material": "Gold/Steel",
  "price_display": "$12,432.00"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `sku` | string |  |
| `name` | string |  |
| `brand` | string |  |
| `model` | string |  |
| `price` | integer |  |
| `currency` | string |  |
| `in_stock` | boolean |  |
| `case_diameter` | string |  |
| `case_material` | string |  |
| `price_display` | string |  |

## Chrono24 Search API

Search Chrono24 listings by keyword and watch filters.

`GET | POST https://api.piloterr.com/v2/chrono24/search` · **300 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | — | Keyword. |
| `page` | number | — | Page, starting at 1. |
| `page_size` | number | — | 30, 60, or 120. |
| `sort_by` | string | — | relevance, price_asc, price_desc, age_desc, or age_asc. |
| `currency` | string | — | USD, EUR, or GBP. |
| `language` | string | — | Chrono24 locale, for example en_US or fr_FR. |
| `max_age_in_days` | number | — | Maximum listing age in days. 0 means no limit. |
| `manufacturer` | string | — | Brand label or id. Comma-separated for several. |
| `model` | string | — | Model label or id. Submariner sends ids 1 and 838. |
| `reference_number` | string | — | Reference added to the keyword. |
| `case_material` | string | — | Case material label or id. |
| `case_diameter` | string | — | Case diameter label or id. |
| `dial_color` | string | — | Dial color label or id. |
| `bracelet_material` | string | — | Bracelet material label or id. |
| `bracelet_color` | string | — | Bracelet color label or id. |
| `clasp_material` | string | — | Clasp material label or id. |
| `styles` | string | — | Style label or id. |
| `other_attributes` | string | — | Other attribute label or id. |
| `specials` | string | — | Specials label or id. |
| `used_or_new` | string | — | used or new, or the Chrono24 id. |
| `year` | string | — | Year, or several years separated by commas. |
| `country` | string | — | Seller country code or label. |
| `price_from` | string | — | Minimum price in the selected currency. |
| `price_to` | string | — | Maximum price in the selected currency. |
| `return_page_source` | boolean | — | Return the rendered HTML instead of the parsed object. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/chrono24/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "rolex",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type Chrono24Search = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    price?: number;
    currency?: string;
    location?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "rolex",
});

const response = await fetch(`https://api.piloterr.com/v2/chrono24/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as Chrono24Search;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/chrono24/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "rolex"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "49946574",
      "url": "https://www.chrono24.com/rolex/submariner-date--id49946574.htm",
      "name": "Rolex Submariner Date",
      "price": 2990,
      "currency": "EUR",
      "location": "US",
      "price_display": "2 990,00 €"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 30,
    "total_pages": 1,
    "total_results": 1
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].price` | integer |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Chrono24 plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Chrono24?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/chrono24/product` **100**, `/v2/chrono24/search` **300**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Chrono24 API return?

Each endpoint returns structured JSON: **Chrono24 Product** — `id`, `sku`, `name`, `brand`, `model`, `price`; **Chrono24 Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].price`, `results[].currency`.

### How do I paginate Chrono24 results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `country`, `language` — see the parameter tables above for accepted values.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Chrono24 is a trademark of its respective owner. This repository is not affiliated with or endorsed by Chrono24. Examples are released under the MIT license.</sub>
