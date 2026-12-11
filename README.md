# Depop Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=depop-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=depop-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=depop-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=depop-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Depop Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/depop?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877) is a data gathering solution allowing you to extract real-time information from Depop effortlessly. This brief guide explains how the Depop Scraper works and provides code examples to understand better how you can use it hassle-free.

- [What is the Depop Scraper?](#what-is-the-depop-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Depop Scraper?

Depop is a resale marketplace where listings are one-off rather than catalogue SKUs, so the
interesting data is in what is being listed right now and at what price. The Depop Scraper is
Oxylabs' Web API pointed at those pages: it handles proxy selection, rendering and retries, and
returns the page so you can parse the fields you need.

Because items are unique and sell once, a collection run captures a moment — which is what makes
scheduling, rather than a one-off pull, the useful pattern here.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877) instead.

## How it works

You can get Depop results by providing your own URLs to our service. We can return the HTML for any Depop page you like.

### Python code example

The example below illustrates how you can get HTML of Depop page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.depop.com/category/womens/bottoms/?categorypath=womens&categorypath=bottoms'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/depop-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"us\"><head><meta charSet=\"utf-8\"/><meta name=\"viewport\" content=\"width=dev ... </html>",
      "created_at": "2023-12-18 10:26:59",
      "updated_at": "2023-12-18 10:27:03",
      "page": 1,
      "url": "https://www.depop.com/category/womens/bottoms/?categorypath=womens&categorypath=bottoms",
      "job_id": "7142460232361325569",
      "status_code": 200
    }
  ]
}
```
With our Depop Scraper, you can smoothly gather all public data from any Depop webpage. Acquire the critical product details, including photographs, seller histories, or shipping details, thereby providing an essential foundation for your market analysis and outperforming your business rivals. If you need assistance, reach out to our support team through live chat or drop us an email at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Resale price research | What comparable items actually list for |
| Brand monitoring | Listings mentioning a brand, and their asking prices |
| Trend spotting | Which categories and styles are being listed more often |
| Seller analysis | A seller's active listings and pricing |
| Inventory sourcing | New listings matching a saved search |
| Authentication signals | Listing text and images for review |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Does it render JavaScript?

Yes — rendering is part of the request, so content drawn in the browser comes back in the response.

### Can I search rather than pass URLs?

Pass the search URL. Each request is one page of results.

### Do listings change between runs?

Constantly — items sell and are removed, so treat each run as a snapshot rather than a diff.

### Is a proxy included?

Yes, proxy selection is handled server-side.

### Is scraping Depop legal?

Public listing data is generally collectable; the site's terms apply, and listings can include personal information. Collect only what you need.

## Learn more

- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877)
- [All e-commerce targets](https://oxylabs.io/products/web-api/scrape/ecommerce/depop?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=depop-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
