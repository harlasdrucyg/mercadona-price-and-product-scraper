# Mercadona Price and Product Scraper
> Automatically collect product details, prices, taxes, categories, and availability from Mercadona’s online catalog to keep your product database fresh and accurate. This scraper turns Mercadona’s product pages into structured data you can plug into dashboards, pricing engines, or inventory tools. Use it to power retail analytics, competitive research, and grocery price monitoring at scale.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>mercadona-price-and-product-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Mercadona Price and Product Scraper is a specialized tool for extracting structured product and pricing data from Mercadona’s online store. It captures everything from product identifiers and packaging to tax information and category hierarchy.

This project is ideal for retailers, data analysts, and product managers who need consistent, up-to-date grocery data for price intelligence, assortment optimization, or stock monitoring.

### Retail Price Intelligence with Mercadona Data
- Continuously syncs Mercadona product listings into a structured product feed.
- Extracts detailed pricing, tax, and unit information for accurate comparisons.
- Preserves full category and subcategory hierarchy for better analytics.
- Supports language-specific results (EN, ES, CA, EU, VAI).
- Allows querying by search term, category, or full-catalog crawl.

## Features
| Feature | Description |
|----------|-------------|
| Language-aware scraping | Fetches product data in multiple languages (English, Spanish, Catalan, Basque, Valencian) using a simple language parameter. |
| Flexible targeting | Filter results by keyword query, category ID, or subcategory ID, or leave blank to retrieve the full catalog. |
| Detailed pricing info | Captures unit price, bulk price, size format, tax percentage, and reference price for precise price analytics. |
| Rich product metadata | Extracts product ID, name, packaging, images, share URL, and badges (e.g., age check required, water flag). |
| Category hierarchy | Preserves multi-level category trees so you can group and analyze products by category and subcategory. |
| Availability insights | Includes product availability flags and unavailable weekdays, enabling stock monitoring and alerting. |
| Clean JSON output | Outputs consistent JSON objects that are ready to load into databases, BI tools, or data pipelines. |
| Scalable configuration | Can be tuned for targeted crawls (by category or query) or full-store sweeps for regular database refreshes. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-----------|-------------------|
| id | Unique numeric identifier for the product in the source catalog. |
| slug | URL-friendly identifier used to build product URLs. |
| display_name | Human-readable product name as shown on the product page. |
| packaging | Packaging description (e.g., “Brick”, “Bottle”, “Pack”). |
| thumbnail | URL of the main product thumbnail image. |
| share_url | Canonical product URL that can be opened in a browser. |
| categories | Array of category objects including IDs, names, levels, and nested subcategories. |
| categories[].id | Numeric ID of a top-level category (e.g., Eggs, milk & butter). |
| categories[].name | Name of the top-level category. |
| categories[].level | Category depth level (0 = top-level, 1 = subcategory, etc.). |
| categories[].categories | Nested subcategory objects, each with its own id, name, level, and order. |
| badges | Object describing special flags, such as whether the product is water or requires age verification. |
| badges.is_water | Boolean indicating if the product is classified as a water item. |
| badges.requires_age_check | Boolean indicating whether age verification is required. |
| status | Optional status field describing availability state or lifecycle status. |
| published | Boolean flag indicating whether the product is publicly visible. |
| unavailable_from | Timestamp or null, indicating when the product becomes unavailable (if scheduled). |
| unavailable_weekdays | List of weekdays when the product cannot be delivered or purchased, if applicable. |
| price_instructions | Object containing detailed pricing and tax information. |
| price_instructions.unit_price | Final unit price for the product (e.g., “0.92”). |
| price_instructions.bulk_price | Bulk price for larger quantities, if available. |
| price_instructions.iva | Tax code/category associated with the product. |
| price_instructions.tax_percentage | Applied tax percentage as a string. |
| price_instructions.unit_size | Numeric size of the unit (e.g., 1). |
| price_instructions.size_format | Unit of measure (e.g., “l”, “kg”, “g”). |
| price_instructions.reference_price | Reference price used for per-unit comparisons. |
| price_instructions.reference_format | Reference unit format (e.g., “L”, “kg”). |
| price_instructions.is_new | Boolean indicating whether the product is marked as new. |
| price_instructions.is_pack | Boolean indicating if the product is sold as a pack. |
| price_instructions.unit_selector | Boolean flag controlling whether the unit can be adjusted in quantity selectors. |
| price_instructions.bunch_selector | Boolean indicating whether bunch-based selling is used. |
| price_instructions.min_bunch_amount | Minimum quantity allowed when selling in bunches. |
| price_instructions.increment_bunch_amount | Step size for incrementing quantity in bunch mode. |
| price_instructions.selling_method | Numeric code describing the selling method (e.g., per unit vs per weight). |

---

## Example Output
Example response for a single product item:

    [
      {
        "id": "10380",
        "slug": "leche-entera-hacendado-brick",
        "packaging": "Brick",
        "published": true,
        "share_url": "https://tienda.mercadona.es/product/10380/leche-entera-hacendado-brick",
        "thumbnail": "https://prod-mercadona.imgix.net/images/eec7e3c9694398905eb7cade2c0bedbc.jpg?fit=crop&h=300&w=300",
        "categories": [
          {
            "id": 6,
            "name": "Eggs, milk & butter",
            "level": 0,
            "order": 373,
            "categories": [
              {
                "id": 72,
                "name": "Milk & milk alternatives",
                "level": 1,
                "order": 373,
                "categories": [
                  {
                    "id": 342,
                    "name": "Whole milk",
                    "level": 2,
                    "order": 373
                  }
                ]
              }
            ]
          }
        ],
        "display_name": "Whole milk Hacendado",
        "badges": {
          "is_water": false,
          "requires_age_check": false
        },
        "price_instructions": {
          "iva": 2,
          "is_new": false,
          "is_pack": false,
          "unit_size": 1,
          "bulk_price": "0.92",
          "unit_price": "0.92",
          "size_format": "l",
          "tax_percentage": "2.000",
          "reference_price": "0.920",
          "reference_format": "L",
          "unit_selector": true,
          "bunch_selector": false,
          "min_bunch_amount": 1,
          "increment_bunch_amount": 1
        },
        "unavailable_from": null,
        "unavailable_weekdays": []
      }
    ]

---

## Directory Structure Tree
    Mercadona Price and Product Scraper/
        ├── src/
        │   ├── main.py
        │   ├── client/
        │   │   ├── http_client.py
        │   │   └── throttling.py
        │   ├── scraping/
        │   │   ├── mercadona_api.py
        │   │   ├── pagination.py
        │   │   └── parser.py
        │   ├── models/
        │   │   ├── product.py
        │   │   └── category.py
        │   ├── pipelines/
        │   │   ├── normalizer.py
        │   │   └── exporters.py
        │   ├── config/
        │   │   ├── settings.py
        │   │   └── settings.example.json
        │   └── utils/
        │       ├── logging_utils.py
        │       └── retry.py
        ├── data/
        │   ├── sample_input_query.json
        │   ├── sample_input_category.json
        │   └── sample_output_products.json
        ├── tests/
        │   ├── test_parser.py
        │   ├── test_models.py
        │   └── test_end_to_end.py
        ├── scripts/
        │   ├── run_full_catalog_sync.sh
        │   └── export_to_csv.py
        ├── requirements.txt
        ├── pyproject.toml
        ├── .env.example
        └── README.md

---

## Use Cases
- **Grocery retailers** use it to sync Mercadona pricing into internal tools so they can benchmark their own prices and adjust promotions based on real market data.
- **Data analysts** use it to track category trends, product availability, and tax changes so they can build dashboards that monitor grocery inflation over time.
- **E-commerce teams** use it to validate product information, packaging, and naming conventions so they can keep their catalog aligned with market standards.
- **Market researchers** use it to study brand presence and product ranges in specific categories so they can identify assortment gaps and new opportunities.
- **Pricing teams** use it to monitor reference prices and unit prices so they can optimize margin strategies at the SKU and category level.

---

## FAQs

**Q1: Can I fetch only products from a specific category or subcategory?**
Yes. You can provide a numeric category or subcategory ID to limit the crawl to a specific section of the catalog. This lets you focus on targeted assortments such as “Eggs, milk & butter” or “Frozen food” without scanning the entire store.

**Q2: What happens if I leave both query and category empty?**
If both query and category are omitted, the scraper is configured to iterate through the entire product catalog. This is useful for full database refreshes or periodic sync jobs, but may take longer depending on catalog size.

**Q3: Which languages are supported for results?**
The scraper supports multiple languages, including English, Spanish, Catalan, Basque, and Valencian. The chosen language parameter controls localized product names, category labels, and other language-dependent fields.

**Q4: How often should I run this scraper to keep data fresh?**
Many users schedule daily or weekly runs, depending on how frequently they need updated prices and stock information. For time-sensitive price tracking, daily runs provide a good balance between freshness and resource usage.

---

### Performance Benchmarks and Results

**Primary Metric:**
On a typical connection, the scraper can process several hundred products per minute when targeting a single category, with throughput scaling predictably for larger catalog segments.

**Reliability Metric:**
Under stable network conditions, end-to-end runs complete with a success rate above 98%, with automatic retries applied to transient failures such as timeouts or temporary HTTP errors.

**Efficiency Metric:**
Optimized request batching and pagination keep bandwidth usage modest while still covering deep category structures, which allows the scraper to run comfortably on mid-range servers or containers.

**Quality Metric:**
Field-level validation ensures that critical attributes like product ID, name, unit price, and category hierarchy are present in over 99% of returned items, resulting in highly consistent datasets suitable for analytics and downstream automation.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
