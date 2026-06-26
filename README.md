# Autotrader UK [$0.75💰/1K] - Car Scraper, Full Detail

Scrape UK car listings from Auto Trader by make, model, price, year, mileage, fuel, and body type. Get full spec, seller details, and per-advert descriptions — with incremental runs that return only new or changed adverts.

**[Autotrader UK [$0.75💰/1K] - Car Scraper, Full Detail on Apify →](https://apify.com/blackfalcondata/autotrader-uk-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🌍 country, ⚙️ transmission, 🏷️ seller type, and more.

**Detail enrichment** — Fetch full descriptions, contact information for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 5.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from the source on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from the source.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Lead generation**
Extract contact details alongside listings to build targeted outreach lists for sales teams, partnerships, or B2B prospecting.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "make": "BMW",
  "model": "3 Series",
  "maxResults": 25,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Optional free-text keyword(s), e.g. "M Sport" or "low mileage". Combine with the make/model filters below to narrow a search. Leave empty to browse purely by the filters. |
| `make` | string | — | Manufacturer to search, e.g. "BMW", "Audi", "Ford". Use the brand name exactly as it appears on Auto Trader. |
| `model` | string | — | Model to search within the chosen make, e.g. "3 Series", "Golf", "Fiesta". |
| `location` | string | — | UK postcode used as the distance anchor, e.g. "SW1A 1AA" or "M1". Results are sorted by distance from this point. |
| `startUrls` | array | `[]` | Paste Auto Trader UK car-search URLs (one per line). Each URL's filters are honored, and results are merged and deduplicated across all URLs. When provided, search URLs take precedence over the filter fields below. |
| `country` | enum | `"GB"` | Market to search. |
| `maxResults` | integer | `25` | Maximum total cars to return (0 = unlimited). The actor self-sizes memory to the run: 256 MB for runs up to 2000 results, 512 MB above that. |
| `minPrice` | integer | — | Lowest price to include, in GBP. |
| `maxPrice` | integer | — | Highest price to include, in GBP. |
| `minYear` | integer | — | Earliest registration year to include, e.g. 2015. |
| `maxYear` | integer | — | Latest registration year to include, e.g. 2023. |
| `minMileage` | integer | — | Lowest mileage to include (miles). |
| `maxMileage` | integer | — | Highest mileage to include (miles). |
| `fuelType` | string | — | Filter by fuel type, exactly as listed on Auto Trader, e.g. "Petrol", "Diesel", "Electric", "Hybrid – Petrol/Electric". |
| `transmission` | enum | — | Filter by gearbox. |
| `bodyType` | string | — | Filter by body style, exactly as listed on Auto Trader, e.g. "Hatchback", "SUV", "Saloon", "Estate", "Coupe", "Convertible", "MPV". |
| `colour` | string | — | Filter by exterior colour, e.g. "Black", "White", "Grey", "Blue". |
| `sellerType` | enum | — | Restrict to trade (dealer) or private sellers. |
| `includeDetails` | boolean | `true` | Fetch each car's full detail page for the richest output (spec, history, running costs, full description, gallery, seller contact). Turn off for a faster, lighter run with the headline fields only. |
| `descriptionMaxLength` | integer | `0` | Truncate the car description to N characters. 0 = no truncation. |
| `compact` | boolean | `false` | Return core fields only (for AI-agent / MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before output. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against the previous run and only output new and changed cars. State Key is optional — it defaults to a stable key derived from your search inputs (keywords, make, model, location, country) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search. Leave empty to auto-generate from the search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip cars whose content matches a car that disappeared in a prior run (cross-run duplicate detection for relisted vehicles). |
| `emitUnchanged` | boolean | `false` | When incremental, also output cars that are unchanged since the previous run (tagged changeType:UNCHANGED). Off by default — incremental runs emit only new and changed cars. |
| `emitExpired` | boolean | `false` | When incremental, also output cars that disappeared since the previous run (tagged changeType:EXPIRED). Only emitted when the run provably enumerated the full result set. Off by default. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when Telegram Bot Token is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of cars included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED cars. Has no effect outside incremental mode. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when WhatsApp Access Token is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "447700900123"). Recipient must have messaged your business number within the last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 90-field schema. Missing values are `null` — never omitted.

- `listingId`
- `listingKey`
- `url`
- `portalUrl`
- `listingType`
- `title`
- `subtitle`
- `attentionGrabber`
- `make`
- `model`
- `trim`
- `year`
- `condition`
- `mileage`
- `registration`
- `registrationDate`
- `fuelType`
- `bodyType`
- `transmission`
- `colour`
- `engineSizeLitres`
- `engineSizeCc`
- `engineDescription`
- `drivetrain`
- `emissionClass`
- `doors`
- `seats`
- `owners`
- `enginePowerBhp`
- `engineTorqueNm`
- `accelerationSec`
- `topSpeedMph`
- `cylinders`
- `lengthMm`
- `widthMm`
- `heightMm`
- `wheelbaseMm`
- `kerbWeightKg`
- `fuelTankLitres`
- `bootSpaceSeatsUpLitres`
- `bootSpaceSeatsDownLitres`
- `co2Emissions`
- `insuranceGroup`
- `taxPerYear`
- `fuelConsumptionAvg`
- `priceText`
- `priceValue`
- `priceCurrency`
- `priceIndicator`
- `priceIndicatorLabel`
- `priceDeviation`
- `priceDeviationValue`
- `adminFee`
- `hasFinance`
- `sellerName`
- `sellerType`
- `sellerId`
- `sellerRating`
- `sellerReviewCount`
- `sellerLogoUrl`
- `sellerWebsite`
- `contactEmail`
- `contactPhone`
- `location`
- `distanceMiles`
- `description`
- `descriptionText`
- `features`
- `featureCount`
- `categoryTags`
- `motExpiry`
- `serviceHistory`
- `vehicleCheckStatus`
- `vehicleCheckSummary`
- `expertReviewRating`
- `expertReviewUrl`
- `imageUrl`
- `galleryUrls`
- `imageCount`
- `videoUrl`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "6055d3dfb69179ecb2b2a4d4f4fd0254ed90ae4e208dbd03040389f5a14e2e46",
  "listingKey": "202604221782794",
  "url": "https://www.autotrader.co.uk/car-details/202604221782794",
  "portalUrl": "https://www.autotrader.co.uk/car-details/202604221782794",
  "listingType": "FEATURED_LISTING",
  "title": "BMW X1",
  "subtitle": "1.5 18i xLine sDrive Euro 6 (s/s) 5dr",
  "attentionGrabber": "HEATED SEATS | PARKING SENSORS",
  "make": "BMW",
  "model": "X1",
  "trim": "xLine",
  "year": 2021
}
```

*Truncated — full records contain 90 fields. See Output fields for the complete schema.*

**[Try Autotrader UK [$0.75💰/1K] - Car Scraper, Full Detail now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/autotrader-uk-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.00075 |

See the [actor on Apify](https://apify.com/blackfalcondata/autotrader-uk-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Bilbasen Scraper](https://apify.com/blackfalcondata/bilbasen-scraper?fpr=1h3gvi) — Denmark's largest car marketplace
- [mobile.de Scraper](https://apify.com/blackfalcondata/mobile-de-scraper?fpr=1h3gvi) — Germany's largest car marketplace

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Autotrader UK [$0.75💰/1K] - Car Scraper, Full Detail](https://apify.com/blackfalcondata/autotrader-uk-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 06*
