# Google Maps Contributor Reviews Scraper

![banner](https://i.ibb.co/DHbv7HHR/google-maps-contrib-reviews-cover.png)

The Google Maps Contributor Reviews Scraper is an Apify actor that extracts the latest public reviews written by a Google Maps contributor (reviewer profile). Provide one or more contributor profile URLs, and the actor returns the reviews per URL with rich place metadata, owner replies, media, and the contributor's profile metrics.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-Ecff9VSaaocODJM9y-9fdm8aIOht-idIkD8aYFY_logos.png" alt="Google Maps Contributor Reviews Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/google-maps-contributor-reviews-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


---


## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.1.3` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `google-maps-contributor-reviews-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## ✨ Key Features

- **Reviewer-first extraction**: Scrapes reviews authored by a specific Google Maps contributor.
- **Place enrichment**: Includes place details such as name, address, coordinates, rating, categories, country, and more.
- **Owner replies & media**: Captures owner replies, review text, images, videos, and structured aspects.
- **Profile metrics**: Enriches each review with the contributor's profile stats (level, points, reviews, photos, answers, etc.).

---

## 💡 Why It's Important

Monitoring a contributor's activity can help you:

- **Understand reviewer influence** across places, categories, and geographies.
- **Analyze sentiment and engagement** through owner replies and aspects.
- **Audit reputation insights** by linking each review to comprehensive place metadata.

---

## 👤 Who Is It For?

- **Local businesses and franchises** tracking brand mentions and responses.
- **Agencies and analysts** studying reviewer behavior and impact.
- **Data teams** building dashboards and pipelines around reviews data.

---

## 🚀 Business Use Cases

- **Reputation monitoring**: Follow prolific contributors who post about your locations.
- **Reviewer profiling**: Aggregate a contributor's footprint, categories, and content types.
- **Content moderation & QA**: Surface replies, timestamps, and aspects for internal checks.

---

## ⚠️ Public Data Limitation

This scraper retrieves only the latest ~10 reviews per provided contributor profile (`startUrl`). It mirrors the public Google Maps interface without authentication, which exposes only the first set of recent reviews. As a result, each `startUrl` yields up to ~10 reviews.

---

## 🛠 Input Schema

```json
{
  "startUrls": [
    { "url": "https://www.google.com/maps/contrib/102461194647441801965?hl=en" }
  ],
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

Notes:

- **Required**: `startUrls` (array of Google Maps contributor profile URLs). Supported forms include:
  - `https://www.google.com/maps/contrib/<CONTRIBUTOR_ID>?hl=en`
  - `https://www.google.com/maps/contrib/<CONTRIBUTOR_ID>/reviews/...`
- Language is normalized to `hl=en` automatically.
- For unauthenticated runs, Google returns only the first ~10 reviews per contributor. The actor mirrors this limit per `startUrl`.
- Configure `proxyConfiguration` as needed for your environment.

---

## 📦 Output Schema

Each dataset item corresponds to a single review authored by the contributor, enriched with `place` and `reviewer` objects, plus media and aspects.

Example item:

```json
{
  "id": "Ci9DQUlRQUNvZENodHljRjlvT25SM2N6aDZRVFF0UWxaelZEWnNkek0xUjFZd05uYxAB",
  "url": "https://www.google.com/maps/reviews/data=!4m8!14m7!1m6!2m5!1sCi9DQUlRQUNvZENodHljRjlvT25SM2N6aDZRVFF0UWxaelZEWnNkek0xUjFZd05uYxAB!2m1!1s0x0:0xcd91729489a76bb8!3m1!1s2@1:CAIQACodChtycF9oOnR3czh6QTQtQlZzVDZsdzM1R1YwNnc%7C%7C?hl=en-GB",
  "rating": 5,
  "text": "Thank you for the absolutely beautiful flowers and wonderful customer service! Your shop is top notch!",
  "createdAt": 1756943722314191,
  "reviewText": {
    "text": "Thank you for the absolutely beautiful flowers and wonderful customer service! Your shop is top notch!",
    "createdAt": 1756943722314191
  },
  "placeReply": {
    "text": "Hilarie, thank you so much for your review and for your business!  We appreciate you and look forward to serving you in the future!",
    "createdAt": 1757342635000000
  },
  "images": [],
  "videos": [],
  "aspects": [],
  "place": {
    "name": "Especially For You Your Downtown Florist",
    "address": "221 W 400 S, Salt Lake City, UT 84101, United States",
    "coordinates": { "lat": 40.760356, "lng": -111.89755269999999 },
    "rating": 4.9,
    "reviewCount": 516,
    "priceRange": null,
    "photo": "https://lh3.googleusercontent.com/gps-cs-s/AC9h4nrQLlcBPftUuYUg2KCCNFKS5enB2Ykg06tKsRLl9qeDmaMuPfTmS78uK17UXHL9_urMSQUr4T3hSUpD6WusIRR-ynFmMUmqjgiw_tzI04DhM3ZqdTZY1Ac6qWZIpCetLSTTp8Ju=w355-h200-k-no",
    "url": "https://www.google.com/maps/place//data=!4m2!3m1!1s0x8752f5126bafadd3:0xcd91729489a76bb8?authuser=-1&hl=en&gl=eg",
    "categories": [
      "Florist",
      "Flower delivery",
      "Flower designer",
      "Flower market",
      "Gift basket store"
    ],
    "country": "United States",
    "countryCode": "US",
    "timezone": "America/Denver"
  },
  "reviewer": {
    "id": "102461194647441801965",
    "name": "Hilarie Sant",
    "profileUrl": "https://www.google.com/maps/contrib/102461194647441801965",
    "profileImage": "https://lh3.googleusercontent.com/a/ACg8ocJvpMzu29bAueBOk0bWNSVkhEs7qQ2CRTECQddnHRtYOhcH9w=s120-c-rp-mo-br100",
    "level": 3,
    "points": 154,
    "nextLevelPoints": 250,
    "numOfReviews": 9,
    "numOfRatings": 2,
    "numOfPhotos": 2,
    "numOfVideos": 0,
    "numOfCaptions": 0,
    "numOfAnswers": 13,
    "numOfEdits": 0,
    "numOfIncorrectReports": 0,
    "numOfPlacesAdded": 0,
    "numOfRoadsAdded": 0,
    "numOfFactsChecked": 0,
    "numOfQAndA": 0
  }
}
```

Notes:

- `createdAt` fields are numeric timestamps. Treat them as Unix timestamps at microsecond precision.
- `images` and `videos` arrays may be empty; when present, items contain a `url`.
- `aspects` may include structured Q&A-like items with `question`, `answerType`, and `answer`.

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: https://www.google.com
