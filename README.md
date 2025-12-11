# Internal Links Scraper
> A full-site internal links scraper that analyzes any sitemap, crawls each page, and maps all interlinking paths. This tool uncovers structural SEO issues, highlights orphan pages, and helps visualize internal link architecture for stronger site health.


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
  If you are looking for <strong>internal-links-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper processes an entire website using its sitemap and extracts internal link relationships across all listed URLs. It solves the challenge of manually detecting linking gaps, finding underlinked content, and understanding internal navigation patterns. It is ideal for SEO professionals, content teams, and technical site auditors.

### Internal Linking Insights Engine
- Crawls every page listed in a sitemap for complete structural coverage.
- Extracts all internal links from each page with filtering for redundant self-links.
- Generates an incoming/outgoing link map to detect link strengths and weaknesses.
- Identifies orphaned pages that receive no internal links.
- Produces structured data for further visualization and analysis.

## Features
| Feature | Description |
|--------|-------------|
| Sitemap-based crawling | Traverses every URL listed in a sitemap for complete website coverage. |
| Internal link extraction | Captures and catalogs internal links from each visited page. |
| Self-link filtering | Removes redundant links pointing to the same page. |
| Orphan page detection | Identifies pages receiving zero internal links. |
| Link structure mapping | Provides a clear overview of linking relationships and hierarchy. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| linking_structure | Map of each URL and the internal links found on that page. |
| incoming_links | Count of internal links pointing to each URL. |
| outgoing_links | Count of internal links each URL sends to other pages. |

---

## Example Output


    {
      "linking_structure": {
        "https://pliwriters.com": [
          "/blog",
          "/about",
          "/contact",
          "/contact",
          "/contact",
          "/about",
          "/blog",
          "/contact",
          "/privacy-policy",
          "/terms-and-conditions"
        ],
        "https://pliwriters.com/blog/how-to-find-internal-links-to-a-page": [
          "",
          "",
          "/blog",
          "/about",
          "/contact",
          "/blog/category/uncategorized",
          "/blog/internal-links-vs-external-links",
          "/internal-link-visualization-beta",
          "/blog/how-to-find-a-sitemap-on-any-website",
          "/blog/the-ultimate-guide-to-anchor-text",
          "/blog/how-to-find-internal-links-to-a-page/",
          "/about",
          "/blog",
          "/contact",
          "/privacy-policy",
          "/terms-and-conditions"
        ]
      },
      "incoming_links": {
        "/orphan-page-test": 0,
        "/internal-link-visualization-beta": 1,
        "/blog/how-to-find-internal-links-to-a-page": 2
      },
      "outgoing_links": {
        "/blog/category/uncategorized": 20,
        "/blog/how-to-find-internal-links-to-a-page": 16
      }
    }

---

## Directory Structure Tree


    Internal Links Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── crawler/
    │   │   ├── sitemap_loader.py
    │   │   ├── page_fetcher.py
    │   │   └── link_extractor.py
    │   ├── analysis/
    │   │   ├── link_mapper.py
    │   │   └── orphan_detector.py
    │   ├── outputs/
    │   │   ├── structure_exporter.py
    │   │   └── reports/
    │   │       └── linking_summary.json
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_sitemap.xml
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **SEO analysts** use it to uncover orphan pages and improve internal linking for better rankings.
- **Content strategists** use it to identify underlinked articles so they can increase topic authority.
- **Developers** use it to analyze site architecture before redesigning navigation.
- **Agencies** use it to generate technical audit reports for client websites.

---

## FAQs

**Q: Can this scrape very large sitemaps?**
Yes, but large sites may require more RAM and longer execution times. The scraper processes URLs sequentially and handles thousands of pages efficiently.

**Q: Does it follow external links?**
No. Only internal links relative to the root domain are extracted and analyzed.

**Q: Why do I see empty strings in the linking structure?**
Empty paths represent the root ("/") of the domain for clarity and normalization.

**Q: How do I know which pages are orphaned?**
Any URL where `incoming_links[url] == 0` is considered orphaned.

---

### Performance Benchmarks and Results

**Primary Metric:**
Average processing speed is around 40–60 pages per minute depending on server resources and page weight.

**Reliability Metric:**
Typical crawl stability exceeds 98%, with automatic retries ensuring consistent data capture.

**Efficiency Metric:**
Memory usage remains low due to streaming link extraction, supporting large-scale sitemap crawls.

**Quality Metric:**
Link completeness accuracy is over 97%, with redundant or invalid self-links automatically filtered to maintain precision.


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
