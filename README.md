[Fortune Scraper](https://apify.com/xtracto/fortune-scraper?fpr=data)

# Fortune Article Scraper

Extract article text, headline, and metadata from **fortune.com** URLs. Fortune covers executive leadership, business strategy, technology, and finance with a focus on the Fortune 500 and global business leaders.

## Why Use This Actor?

- **Bypasses paywall** - full article content accessible via HTTP without a subscription.
- **Executive news monitoring** - track Fortune coverage of CEOs, boards, and corporate strategy.
- **Business intelligence** - follow Fortune 500 company news and quarterly performance stories.
- **Finance and markets** - access Fortune financial analysis and market commentary.
- **Corporate culture research** - Fortune Best Companies to Work For data and workplace trend coverage.

## How It Works

This actor uses **only HTTP requests** - no browser, no Selenium, no Playwright. Articles are extracted in seconds with RAM usage well under 256 MB.

## Input

```
{
  "url": "https://fortune.com/2026/04/12/example-article/",
  "urls": [
    "https://fortune.com/2026/04/12/article-one/",
    "https://fortune.com/2026/04/11/article-two/"
  ]
,
  "mode": "article",
  "limit": 10
}
```

## Output

```
{
  "url": "https://fortune.com/2026/04/20/coco-delivery-robots-blind-users-blindsquare-hazards-sidewalk/",
  "source": "Fortune",
  "title": "Exclusive: Your delivery robot will now offer the blind real-time, on-the-ground eyes around sidewalk hazards | Fortune",
  "content": "Coco Robotics, the Los Angeles-based startupoperating roughly 10,000 delivery botsacross the United States and Europe, is partnering withBlindSquareto remit real-time sidewalk hazard data directly to visually impaired pedestrians. The partnership, announced today, will go live across all six of Coco’s operating markets: Los Angeles, Miami, Chicago, and Jersey City in the U.S. and Helsinki and Turku in Finland....",
  "published_date": "2026-04-20T07:05:00-00:00",
  "modified_date": "2026-04-20T07:05:21-00:00",
  "authors": [
    "Catherina Gioino"
  ],
  "description": "Coco Robotics is partnering with BlindSquare, the world's most popular GPS app for the blind, to turn data from delivery robots into spoken alerts."
}
```

## Fetch Latest News

Set `mode` to `"latest"` to fetch the newest article URLs and titles from Fortune instead of extracting a single article.

**Input:**

```
{
  "mode": "latest",
  "limit": 10
}
```

**Output** - array of objects:

```
[
  {
    "url": "https://fortune.com/2026/04/20/coco-delivery-robots-blind-users-blindsquare-hazards-sidewalk/",
    "title": "Exclusive: Your delivery robot will now offer the blind real-time, on-the-ground eyes around sidewalk hazards",
    "published_date": "Mon, 20 Apr 2026 07:05:00 +0000",
    "source": "Fortune"
  }
  //...
]
```

## Other News Actors

Need a different news source? All actors in this collection:

| Actor | Source |
| --- | --- |
| [`aljazeera-scraper`](https://apify.com/xtracto/aljazeera-scraper) | Al Jazeera |
| [`apnews-scraper`](https://apify.com/xtracto/apnews-scraper) | AP News |
| [`bbc-scraper`](https://apify.com/xtracto/bbc-scraper) | BBC News |
| [`cnbc-scraper`](https://apify.com/xtracto/cnbc-scraper) | CNBC |
| [`forbes-scraper`](https://apify.com/xtracto/forbes-scraper) | Forbes |
| [`fortune-scraper`](https://apify.com/xtracto/fortune-scraper) | Fortune |
| [`ft-scraper`](https://apify.com/xtracto/ft-scraper) | Financial Times |
| [`guardian-scraper`](https://apify.com/xtracto/guardian-scraper) | The Guardian |
| [`msn-scraper`](https://apify.com/xtracto/msn-scraper) | MSN News |
| [`nytimes-scraper`](https://apify.com/xtracto/nytimes-scraper) | New York Times |
| [`reuters-scraper`](https://apify.com/xtracto/reuters-scraper) | Reuters |
| [`scmp-scraper`](https://apify.com/xtracto/scmp-scraper) | South China Morning Post |
| [`techcrunch-scraper`](https://apify.com/xtracto/techcrunch-scraper) | TechCrunch |
| [`upi-scraper`](https://apify.com/xtracto/upi-scraper) | UPI |
| [`yahoo-finance-scraper`](https://apify.com/xtracto/yahoo-finance-scraper) | Yahoo Finance |
| [`smart-news-loader`](https://apify.com/xtracto/smart-news-loader) | Any URL - adaptive HTTP loader |
| [`bloomberg-scraper`](https://apify.com/xtracto/bloomberg-news-article-scraper) | Bloomberg |

All actors support `mode: "latest"` for fetching newest article URLs from each source.