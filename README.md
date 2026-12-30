<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tradeaplane-scraper"><img src="images/banner.png" alt="Trade-A-Plane Scraper API by Piloterr – scrape Trade-A-Plane data as JSON" width="100%"></a>
</p>

# Trade-A-Plane Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tradeaplane-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Trade-A-Plane Scraper API** lets you extract public data from Trade-A-Plane as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Trade-A-Plane Listing API** — Read one Trade-A-Plane aircraft or engine advert from its URL: price, condition, location, description, photos and specifications.
- **Trade-A-Plane Search API** — Search Trade-A-Plane aircraft and engine classifieds by keyword or search URL, with prices, sellers, locations and links for market tracking.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Trade-A-Plane Listing API](#trade-a-plane-listing-api) | `/v2/tradeaplane/listing` | 200 | Read one Trade-A-Plane aircraft or engine advert from its URL |
| [Trade-A-Plane Search API](#trade-a-plane-search-api) | `/v2/tradeaplane/search` | 200 | Search Trade-A-Plane aircraft and engine classifieds by keyword or search URL, with prices, sellers, locations and links for market tracking. |

## Table of contents

- [How it works](#how-it-works)
- [Trade-A-Plane Listing API](#trade-a-plane-listing-api)
- [Trade-A-Plane Search API](#trade-a-plane-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tradeaplane-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Trade-A-Plane Listing API

Read one Trade-A-Plane aircraft or engine advert from its URL: price, condition, location, description, photos and specifications.

`GET | POST https://api.piloterr.com/v2/tradeaplane/listing` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of one advert on www.trade-a-plane.com, or its path starting with /search, with a numeric listing_id. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/tradeaplane/listing",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.trade-a-plane.com/search?category_level1=Piston+Engine&make=ROLLS+ROYCE&model=PACKARD+V-1650&listing_id=2419556&s-type=engine",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type TradeAPlaneListing = {
  url?: string;
  city?: string;
  make?: string;
  year?: number;
  model?: string;
  phone?: unknown;
  price?: number;
  title?: string;
  images?: string[];
  region?: string;
  seller?: unknown;
  country?: string;
  category?: string;
  currency?: string;
  warranty?: unknown;
  condition?: string;
  listing_id?: string;
  price_note?: string;
  description?: string;
  postal_code?: string;
  sale_status?: string;
  listing_type?: string;
  price_display?: string;
  specifications?: {
    name?: string;
    value?: string;
  }[];
};

const params = new URLSearchParams({
  "query": "https://www.trade-a-plane.com/search?category_level1=Piston+Engine&make=ROLLS+ROYCE&model=PACKARD+V-1650&listing_id=2419556&s-type=engine",
});

const response = await fetch(`https://api.piloterr.com/v2/tradeaplane/listing?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TradeAPlaneListing;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/tradeaplane/listing
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.trade-a-plane.com/search?category_level1=Piston+Engine&make=ROLLS+ROYCE&model=PACKARD+V-1650&listing_id=2419556&s-type=engine"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.trade-a-plane.com/search?category_level1=Piston+Engine&make=ROLLS+ROYCE&model=PACKARD+V-1650&listing_id=2419556&s-type=engine",
  "city": "Spring",
  "make": "ROLLS ROYCE",
  "year": null,
  "model": "PACKARD V-1650",
  "phone": null,
  "price": 61750,
  "title": "ROLLS ROYCE PACKARD V-1650",
  "images": [
    "https://dsgiipnwy1jd8.cloudfront.net/eyJrZXkiOiIxMTAyNjQ4LmpwZyIsImVkaXRzIjp7InJlc2l6ZSI6eyJmaXQiOiJjb250YWluIiwiYmFja2dyb3VuZCI6eyJyIjoy…",
    "https://dsgiipnwy1jd8.cloudfront.net/eyJlZGl0cyI6eyJzbWFydE92ZXJsYXkiOnsia2V5Ijoid2F0ZXJtYXJrLnBuZyIsImJ1Y2tldCI6InRhcC1hc3NldHMxIn0sInJl…"
  ],
  "region": "TX",
  "seller": null,
  "country": "USA",
  "category": "Piston Engine",
  "currency": "USD",
  "warranty": null,
  "condition": "Overhauled",
  "listing_id": "2419556",
  "price_note": "OBO Will Consider All Trades",
  "description": "Set of -9 heads and banks on transport plates, Going to be having them refreshed at a maintenance shop of your choice, $61,750. These als…",
  "postal_code": "77379",
  "sale_status": "For Sale",
  "listing_type": "engine",
  "price_display": "$61,750",
  "specifications": [
    {
      "name": "Sale Status",
      "value": "For Sale"
    },
    {
      "name": "Category",
      "value": "Piston Engine"
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | URL of the advert on trade-a-plane.com. |
| `city` | string | City where the aircraft or engine is located. |
| `make` | string | Manufacturer. |
| `year` | number | Year at the start of the title, or null. |
| `model` | string | Model of the aircraft or engine, such as 172. |
| `phone` | null | Seller phone number. |
| `price` | integer | Asking price as a number, or null. |
| `title` | string | Advert title. |
| `images` | string[] | Photo URLs published with the advert. |
| `region` | string | State or region code. |
| `seller` | null | Seller name. |
| `country` | string | Country where the aircraft or engine is located. |
| `category` | string | Category, such as Piston Engine. |
| `currency` | string | USD when a price is given. |
| `warranty` | null | Warranty wording, or null when not listed. |
| `condition` | string | Condition, such as Overhauled. |
| `listing_id` | string | Advert identifier. |
| `price_note` | string | Extra line next to the price. |
| `description` | string | Text of the advert. |
| `postal_code` | string | Postal code. |
| `sale_status` | string | Sale status, such as For Sale. |
| `listing_type` | string | aircraft or engine. |
| `price_display` | string | Price as text. |
| `specifications[]` | object[] | Name and value pairs shown on the advert. |
| `specifications[].name` | string |  |

## Trade-A-Plane Search API

Search Trade-A-Plane aircraft and engine classifieds by keyword or search URL, with prices, sellers, locations and links for market tracking.

`GET | POST https://api.piloterr.com/v2/tradeaplane/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a www.trade-a-plane.com search URL with s-type set to aircraft or engine and without listing_id. A keyword also needs listing_type. |
| `listing_type` | string | — | aircraft or engine. Required when query is a keyword, ignored when query is a URL. |
| `page` | number | — | Results page, from 1. It replaces any page number written in a URL query. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/tradeaplane/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "cessna 172",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type TradeAPlaneSearch = {
  results?: {
    url?: string;
    city?: string;
    make?: string;
    year?: number;
    image?: string;
    model?: string;
    phone?: string;
    price?: number;
    title?: string;
    region?: string;
    seller?: string;
    country?: string;
    summary?: string;
    category?: string;
    currency?: string;
    position?: number;
    condition?: unknown;
    listing_id?: string;
    total_time?: string;
    updated_at?: string;
    listing_type?: string;
    registration?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "cessna 172",
});

const response = await fetch(`https://api.piloterr.com/v2/tradeaplane/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TradeAPlaneSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/tradeaplane/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "cessna 172"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.trade-a-plane.com/search?category_level1=Single+Engine+Piston&make=CESSNA&model=172&listing_id=2454191&s-type=aircraft",
      "city": "Pullman",
      "make": "CESSNA",
      "year": 1977,
      "image": "https://dsgiipnwy1jd8.cloudfront.net/eyJlZGl0cyI6eyJyZXNpemUiOnsiYmFja2dyb3VuZCI6eyJhbHBoYSI6MSwiZyI6MjU1LCJyIjoyNTUsImIiOjI1NX0sIndpZHRo…",
      "model": "172",
      "phone": "example",
      "price": 154500,
      "title": "1977 CESSNA 172",
      "region": "WA",
      "seller": "example",
      "country": "USA",
      "summary": "Opportunity to own a unique clean tailwheel R172K Hawk XP. This 172 has a 210 hp engine, and a constant speed prop. Low time Continental …",
      "category": "Single Engine Piston",
      "currency": "USD",
      "position": 4,
      "condition": null,
      "listing_id": "2454191",
      "total_time": "3580",
      "updated_at": "11/18/2026",
      "listing_type": "aircraft",
      "registration": "N5205V",
      "price_display": "$154,500"
    },
    {
      "url": "https://www.trade-a-plane.com/search?category_level1=Single+Engine+Piston&make=CESSNA&model=172&listing_id=2463072&s-type=aircraft",
      "city": "Auburn",
      "make": "CESSNA",
      "year": 1956,
      "image": "https://dsgiipnwy1jd8.cloudfront.net/eyJidWNrZXQiOiJ0YXAtYXNzZXRzMSIsImtleSI6IjE3MjU0NjkuanBnIiwiZWRpdHMiOnsic21hcnRPdmVybGF5Ijp7ImJ1Y2tl…",
      "model": "172",
      "phone": "example",
      "price": 79500,
      "title": "1956 CESSNA 172",
      "region": "WA",
      "seller": "example",
      "country": "USA",
      "summary": "Fantastic opportunity to purchase a fun, economical, and well-equipped 1956 Cessana 172 Taildragger! Featuring the Fravel Conventional Co…",
      "category": "Single Engine Piston",
      "currency": "USD",
      "position": 5,
      "condition": null,
      "listing_id": "2463072",
      "total_time": "3568",
      "updated_at": "12/15/2026",
      "listing_type": "aircraft",
      "registration": "N8377H",
      "price_display": "$79,500"
    }
  ],
  "pagination": {
    "next": "https://www.trade-a-plane.com/filtered/search?s-type=aircraft&s-keyword-search=cessna+172&s-original-search=cessna+172&s-page=2",
    "page": 1,
    "per_page": 24,
    "total_pages": 3,
    "total_results": 65
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listing cards: position, listing_id, title, url, listing_type, category, year, make, model, image, price, price_display, currency, condition, registration, tota |
| `results[].url` | string |  |
| `results[].city` | string |  |
| `results[].make` | string |  |
| `results[].year` | integer |  |
| `results[].image` | string |  |
| `results[].model` | string |  |
| `results[].phone` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].region` | string |  |
| `results[].seller` | string |  |
| `results[].country` | string |  |
| `results[].summary` | string |  |
| `results[].category` | string |  |
| `results[].currency` | string |  |
| `results[].position` | integer |  |
| `results[].condition` | null |  |
| `results[].listing_id` | string |  |
| `results[].total_time` | string |  |
| `results[].updated_at` | string |  |
| `results[].listing_type` | string |  |
| `results[].registration` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page (results on this page), total_results, total_pages and next (URL of the following results page on Trade-A-Plane, or null). |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Listing | Search |
|---|---|---|
| cURL (Bash) | [`listing`](examples/curl/listing.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`listing`](examples/php/listing.php) | [`search`](examples/php/search.php) |
| C# | [`listing`](examples/csharp/Listing.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`listing`](examples/go/listing.go) | [`search`](examples/go/search.go) |
| Java | [`listing`](examples/java/ListingExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`listing`](examples/ruby/listing.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`listing`](examples/nodejs/listing.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Trade-A-Plane plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=tradeaplane-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Trade-A-Plane?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/tradeaplane/listing` **200**, `/v2/tradeaplane/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=tradeaplane-scraper) for plans.

### What data does the Trade-A-Plane API return?

Each endpoint returns structured JSON: **Trade-A-Plane Listing** — `url`, `city`, `make`, `year`, `model`, `phone`; **Trade-A-Plane Search** — `results[]`, `results[].url`, `results[].city`, `results[].make`, `results[].year`, `results[].image`.

### How do I paginate Trade-A-Plane results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=tradeaplane-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=tradeaplane-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tradeaplane-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=tradeaplane-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Trade-A-Plane is a trademark of its respective owner. This repository is not affiliated with or endorsed by Trade-A-Plane. Examples are released under the MIT license.</sub>
