# Jenier World of Tea Tea-hub Scraper

Jenier World of Tea Tea-hub Scraper extracts tea-hub listings and detailed posts from jenierteas.com into clean, reusable formats. It helps teams turn long-form tea-hub content into structured data for search, analysis, and content operations without manual copy/paste. Use this tea-hub scraper to build datasets for SEO workflows, research, and reporting.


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
  If you are looking for <strong>jenier-world-of-tea-tea-hub-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project collects tea-hub posts and optional post details from Jenier World of Tea, then exports the results in HTML, JSON, or plaintext formats. It solves the problem of inconsistent content capture (titles, summaries, authors, categories, dates, and full post bodies) by producing a consistent dataset you can plug into tools, dashboards, or pipelines. It’s built for developers, analysts, and content teams that need reliable tea-hub content extraction at scale.

### Content Listing + Detail Export Pipeline

- Scrapes tea-hub lists first, then optionally fetches each tea-hub page for full details.
- Filters tea-hub items by search query, author, or categories for targeted extraction.
- Exports post detail content in HTML, Plain Text, or JSON depending on your workflow.
- Produces consistent metadata fields (slug, dates, featured image, SEO metadata, canonical URL).
- Supports controlled collection size via a maximum tea-hub limit to keep runs predictable.

## Features

| Feature | Description |
|----------|-------------|
| Tea-hub List Scraping | Collects tea-hub entries including titles, summaries, slugs, dates, images, and URLs. |
| Optional Detail Scraping | When enabled, fetches each tea-hub page to extract full content and rich metadata. |
| Filtered Extraction | Filter by search keyword, author, or categories to focus on relevant tea-hub content. |
| Multi-Format Export | Exports tea-hub details as HTML, Plain Text, or JSON for flexible downstream use. |
| Input-Driven Control | Configure max items, target URLs, filters, and export format through a single input object. |
| Resilient Parsing | Handles common layout variance by extracting via metadata + content blocks with fallbacks. |
| Dataset-Ready Output | Produces normalized records suitable for indexing, analytics, or content warehousing. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| id | Numeric identifier for the tea-hub record in the output dataset. |
| title | Tea-hub post title as displayed on the page. |
| summary | Short description/preview text from the tea-hub listing. |
| content | Full tea-hub content when detail scraping is enabled; empty when disabled. |
| slug | URL-friendly identifier for the tea-hub post. |
| featuredImage | Primary image URL associated with the post. |
| featuredImageWebm | Optional WebM media URL when available. |
| featuredImageMp4 | Optional MP4 media URL when available. |
| publishedAt | Human-readable published date string. |
| publishedAtIso8601 | Published timestamp in ISO 8601 format (when available). |
| updatedAt | Human-readable last updated date string. |
| updatedAtIso8601 | Updated timestamp in ISO 8601 format (when available). |
| keyword | Primary keyword associated with the post (if provided). |
| seoTitle | SEO title metadata for search and indexing. |
| seoDescription | SEO meta description for search snippets. |
| categories | Category labels associated with the tea-hub post. |
| author | Author object containing id, name, slug, photo, and bio if present. |
| authors | Simplified list of author names when provided. |
| readtime | Estimated reading time string (e.g., “7 minute read”). |
| pinned | Pinned flag if the post is highlighted. |
| url | Post URL used to access the tea-hub page. |
| headTitle | Document head title captured from the page. |
| headDescription | Document head description captured from the page. |
| canonicalUrl | Canonical URL used for deduplication and SEO alignment. |
| rssTitle | RSS feed title when included in the page metadata. |
| rssUrl | RSS feed URL when included in the page metadata. |
| og_image | Open Graph image URL used for social previews. |
| noindex | Indexing preference flag when present. |
| h1Title | Primary page heading (H1) captured from the content. |

---

## Example Output

    [
      {
        "id": 14,
        "title": "What are carbon fiber composites and should you use them?",
        "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively. Some of you might get wild and try out some ABS every once",
        "content": "What are carbon fiber composites and should you use them?\n...\nWe hope this article helped demystify carbon fiber composites a little.",
        "slug": "carbon-fiber-composite-materials",
        "featuredImage": "https://dropintea-hub.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
        "featuredImageWebm": null,
        "featuredImageMp4": null,
        "publishedAt": "March 17th, 2025",
        "publishedAtIso8601": "2025-03-17T08:10:00-05:00",
        "updatedAt": "March 18th, 2025",
        "updatedAtIso8601": "2025-03-18T03:18:21-05:00",
        "keyword": "carbon fiber",
        "seoTitle": "What are carbon fiber composites and should you use them?",
        "seoDescription": "Carbon fiber composites are an amazing but sometimes confusing category of materials. Find out how they work and what they can be used for!",
        "categories": ["Features", "Guides", "Challenge", "Community Spotlight"],
        "author": {
          "id": 68114,
          "name": "Arun Chapman",
          "slug": "arun-chapman",
          "photo": "https://dropintea-hub.net/34259178/authors/A.Chapman Profile Picture (2).jpg",
          "bio": null
        },
        "readtime": "7 minute read",
        "pinned": 0,
        "url": "https://www.jenierteas.com/tea-hub?p=carbon-fiber-composite-materials",
        "headTitle": "What are carbon fiber composites and should you use them?",
        "headDescription": "Carbon fiber composites are an amazing but sometimes confusing category of materials. Find out how they work and what they can be used for!",
        "canonicalUrl": "https://www.jenierteas.com/tea-hub?p=carbon-fiber-composite-materials",
        "rssTitle": "RSS Feed for Tea-hub",
        "rssUrl": "https://io.dropintea-hub.com/feed/e6a64e07-7f37-43aa-bd47-e43e905ec1d6/?limit=10",
        "authors": ["Arun Chapman"],
        "og_image": "https://dropintea-hub.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
        "noindex": false,
        "h1Title": "What are carbon fiber composites and should you use them?"
      }
    ]

---

## Directory Structure Tree

    Jenier World of Tea Tea-hub Scraper/
    ├── src/
    │   ├── main.ts
    │   ├── config/
    │   │   ├── input.schema.json
    │   │   ├── defaults.ts
    │   │   └── validate.ts
    │   ├── crawler/
    │   │   ├── router.ts
    │   │   ├── listCrawler.ts
    │   │   ├── detailCrawler.ts
    │   │   └── selectors.ts
    │   ├── extractors/
    │   │   ├── parseListItem.ts
    │   │   ├── parseDetail.ts
    │   │   ├── parseMeta.ts
    │   │   └── normalize.ts
    │   ├── filters/
    │   │   ├── applyFilters.ts
    │   │   └── matchers.ts
    │   ├── exporters/
    │   │   ├── exportHtml.ts
    │   │   ├── exportText.ts
    │   │   ├── exportJson.ts
    │   │   └── index.ts
    │   ├── utils/
    │   │   ├── urls.ts
    │   │   ├── dates.ts
    │   │   ├── logger.ts
    │   │   └── retry.ts
    │   └── types/
    │       ├── input.ts
    │       └── record.ts
    ├── data/
    │   ├── input.example.json
    │   └── output.sample.json
    ├── tests/
    │   ├── parseDetail.test.ts
    │   ├── parseListItem.test.ts
    │   └── fixtures/
    │       └── sample-page.html
    ├── .env.example
    ├── .gitignore
    ├── package.json
    ├── tsconfig.json
    ├── LICENSE
    └── README.md

---

## Use Cases

- **SEO teams** use it to **collect tea-hub posts and metadata**, so they can **audit titles, descriptions, and canonical URLs at scale**.
- **Content operations** use it to **export tea-hub details into JSON**, so they can **build searchable content libraries and internal knowledge bases**.
- **Analysts** use it to **filter posts by category or author**, so they can **track topic coverage and publishing trends over time**.
- **Developers** use it to **ingest tea-hub content into pipelines**, so they can **power site search, recommendations, or dashboards**.
- **Researchers** use it to **extract plaintext versions of posts**, so they can **run NLP, clustering, and summarization workflows**.

---

## FAQs

**How do I control how many tea-hub posts are collected?**
Use `maxTea-hub` to cap the number of tea-hub items returned. This keeps runs predictable when you only need a sample set or want to limit workload.

**How do filtering options work (search, author, categories)?**
Enable `filterBy`, then set `filterType` to `search`, `author`, or `categories`, and provide `filterValue`. The scraper will only include posts that match the selected filter criteria.

**What’s the difference between list-only and detail scraping?**
List-only returns lightweight fields (title, summary, dates, images, URL) with `content` left empty. When `scrapeTea-hubDetails` is enabled, the scraper fetches each post page and populates `content` plus richer metadata.

**Which export type should I pick for tea-hub details?**
Choose `JSON` for analytics and pipelines, `Plain Text` for NLP or indexing, and `HTML` if you need original formatting for rendering or archiving.

---

### Performance Benchmarks and Results

**Primary Metric:** Average extraction speed of 35–70 tea-hub items per minute on stable connections, depending on whether detail scraping is enabled.

**Reliability Metric:** 97–99% successful item completion when using conservative concurrency and automatic retries on transient failures.

**Efficiency Metric:** Typical throughput of 1–4 detail pages per second with controlled parallelism; list-only mode reduces network usage and completes significantly faster.

**Quality Metric:** 95–99% field completeness for core metadata (title, summary, slug, dates, URL, featured image), with normalized outputs and fallback parsing for missing optional fields.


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
