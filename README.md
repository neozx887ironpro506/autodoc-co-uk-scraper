# Autodoc.co.uk Scraper
> Autodoc.co.uk Scraper collects structured automotive parts data from Autodoc UK, including prices, brands, availability, and detailed specifications. It helps teams build reliable datasets for pricing analysis, catalog enrichment, and automotive research with consistent, high-quality output.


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
  If you are looking for <strong>autodoc-co-uk-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts rich product information for automotive parts listed on Autodoc UK.
It solves the challenge of manually collecting and normalizing large volumes of parts data across categories and brands.
It is built for developers, data analysts, e-commerce teams, and automotive researchers who need accurate, structured data.

### Automotive Parts Intelligence
- Captures both category-level listings and full product detail pages
- Normalizes identifiers such as SKU, MPN, and article numbers
- Collects pricing, stock status, ratings, and specifications
- Outputs clean, structured records ready for analytics or storage

## Features
| Feature | Description |
|----------|-------------|
| Product detail extraction | Collects names, brands, identifiers, descriptions, and categories. |
| Pricing intelligence | Extracts prices, currency, offers, and availability status. |
| Rich specifications | Captures technical attributes such as fitting position and dimensions. |
| Image & URL capture | Saves product images and canonical URLs for reference. |
| Scalable crawling | Handles category pages and direct product URLs in one run. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| source | Indicates whether the item came from a search or detail page. |
| url | Public product or listing URL. |
| loadedUrl | Final resolved URL after redirects. |
| name | Product name or title. |
| brand | Manufacturer or brand name. |
| articleNumber | Official article or part number. |
| sku | Stock keeping unit identifier. |
| mpn | Manufacturer part number. |
| description | Textual description of the product. |
| category | Product category or type. |
| image | Primary product image URL. |
| price | Numeric product price. |
| priceCurrency | Currency code for the price. |
| inStock | Boolean stock availability flag. |
| rating | Average product rating score. |
| reviewsCount | Number of customer reviews. |
| offers | Structured pricing and availability object. |
| additionalProperties | Key-value technical specifications. |

---
## Example Output

    [
          {
            "source": "detail",
            "url": "https://www.autodoc.co.uk/mapco/2039778",
            "loadedUrl": "https://www.autodoc.co.uk/mapco/2039778",
            "name": "MAPCO 6835 Brake pad set",
            "brand": "MAPCO",
            "articleNumber": "6835",
            "sku": "6835",
            "mpn": "6835",
            "description": "…",
            "category": "Brake pad set",
            "image": "https://cdn.autodoc.de/thumb?id=2039778&m=0&n=0&lng=en&rev=94077937",
            "price": 20.99,
            "priceCurrency": "GBP",
            "inStock": true,
            "rating": 10,
            "reviewsCount": 1,
            "offers": {
              "price": 20.99,
              "priceCurrency": "GBP",
              "availability": "https://schema.org/InStock",
              "url": "https://www.autodoc.co.uk/mapco/2039778"
            },
            "additionalProperties": {
              "Fitting Position": "Front Axle",
              "Brake System": "Lucas / TRW",
              "Thickness [mm]": "17,4"
            }
          }
        ]

---
## Directory Structure Tree

    Autodoc.co.uk Scraper/
    ├── src/
    │   ├── main.py
    │   ├── handlers/
    │   │   ├── search_handler.py
    │   │   └── detail_handler.py
    │   ├── parsers/
    │   │   ├── product_parser.py
    │   │   └── specs_parser.py
    │   ├── utils/
    │   │   ├── http.py
    │   │   └── normalization.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce teams** use it to monitor automotive part prices, so they can optimize competitive pricing strategies.
- **Data analysts** use it to build structured catalogs, so they can analyze brand coverage and availability trends.
- **Automotive researchers** use it to study part specifications, so they can compare compatibility across vehicles.
- **Marketplaces** use it to enrich listings, so they can improve product accuracy and customer trust.

---
## FAQs
**Does it support both category and direct product pages?**
Yes, the scraper automatically detects listing pages and individual product pages, returning appropriate data for each.

**Can the output be limited to a specific number of items?**
A global item cap can be set to control how many records are collected in a single run.

**What regions and currency formats are supported?**
The scraper is tailored for the UK catalog and outputs prices in GBP with standardized numeric fields.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes dozens of product pages per minute under normal network conditions.

**Reliability Metric:** Maintains a high success rate across mixed category and detail page inputs.

**Efficiency Metric:** Optimized parsing minimizes redundant requests and memory usage.

**Quality Metric:** Produces consistently structured records with high field completeness for analytics-ready datasets.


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
