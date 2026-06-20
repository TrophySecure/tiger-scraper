[Tiger Scraper](https://apify.com/studio-amba/tiger-scraper?fpr=data)

# Flying Tiger Copenhagen Scraper

Collects product data from Flying Tiger Copenhagen's online store (flyingtiger.com). The site runs on Shopify, so the scraper leverages Shopify's predictable URL patterns and JSON-LD product markup.

## Input options

| Field | Type | Description |
| --- | --- | --- |
| `startUrls` | Array | Collection or product URLs |
| `searchQuery` | String | Search for products by keyword |
| `maxResults` | Integer | Max items (default: 100) |
| `proxyConfiguration` | Object | Proxy settings |

Without any input, it scrapes the full `/collections/all` page.

## What gets extracted

Each product returns: `name`, `brand` (always "Flying Tiger Copenhagen"), `price` (EUR), `sku`, `inStock`, `imageUrl`, `imageUrls`, `description`, `category`, and optionally `originalPrice` for sale items.

## Example

```
{
    "name": "Reusable Water Bottle 500ml",
    "brand": "Flying Tiger Copenhagen",
    "price": 5.00,
    "currency": "EUR",
    "sku": "3800210",
    "inStock": true,
    "url": "https://flyingtiger.com/products/reusable-water-bottle-500ml",
    "imageUrl": "https://cdn.shopify.com/s/files/...",
    "category": "Kitchen",
    "scrapedAt": "2026-03-16T10:00:00.000Z"
}
```

## Technical details

- Built on CheerioCrawler -- no browser required.
- Product data comes from JSON-LD `Product` schema embedded on each page.
- Shopify pagination (rel="next" links) is followed automatically.
- Sold-out detection based on `.btn--sold-out` and `[disabled]` form elements.
- Flying Tiger's product range rotates seasonally, so catalog size varies.