# Tool Registry

Tools and integrations that ASO skills can use for real-time App Store data.

## app-talks — Primary Integration

[app-talks](https://app-talks.com) provides real-time App Store intelligence via REST API and MCP Server.

### Connection Methods

| Method | Best For | Setup |
|--------|----------|-------|
| **MCP Server** | Claude Code, Cursor, AI agents | Add to MCP config |
| **REST API** | Scripts, dashboards, custom tools | HTTP requests with API key |

### Capability Matrix

| Capability | REST API | MCP Tool | Integration Guide |
|-----------|----------|----------|-------------------|
| App metadata & lookup | `GET /v1/apps/:id` | `get_app` | [app-talks.md](integrations/app-talks.md) |
| App intelligence (downloads, revenue) | `GET /v1/apps/:id/intelligence` | `get_app_intelligence` | [app-talks.md](integrations/app-talks.md) |
| User reviews | `GET /v1/apps/:id/reviews` | `get_app_reviews` | [app-talks.md](integrations/app-talks.md) |
| App keyword rankings | `GET /v1/apps/:id/keywords` | `get_app_keywords` | [app-talks.md](integrations/app-talks.md) |
| Keyword rank trends | `GET /v1/apps/:id/keywords/trends` | `get_keyword_trends` | [app-talks.md](integrations/app-talks.md) |
| Country rankings | `GET /v1/apps/:id/country-rankings` | `get_country_rankings` | [app-talks.md](integrations/app-talks.md) |
| Screenshots | `GET /v1/apps/:id/screenshots` | — | [app-talks.md](integrations/app-talks.md) |
| Competitor screenshots | `GET /v1/apps/:id/screenshots/competitors` | — | [app-talks.md](integrations/app-talks.md) |
| Keyword search volume & difficulty | `GET /v1/keywords/metrics` | `get_keyword_metrics` | [app-talks-keywords.md](integrations/app-talks-keywords.md) |
| Keyword suggestions | `GET /v1/keywords/suggestions` | `get_keyword_suggestions` | [app-talks-keywords.md](integrations/app-talks-keywords.md) |
| Keyword rankings | `GET /v1/keywords/ranks` | `get_keyword_ranks` | [app-talks-keywords.md](integrations/app-talks-keywords.md) |
| Keyword comparison | `GET /v1/keywords/compare` | `compare_keywords` | [app-talks-keywords.md](integrations/app-talks-keywords.md) |
| Trending keywords | `GET /v1/keywords/trending` | `get_trending_keywords` | [app-talks-keywords.md](integrations/app-talks-keywords.md) |
| ASO audit | — | `aso_full_audit` | [app-talks-aso.md](integrations/app-talks-aso.md) |
| Metadata validation | — | `aso_validate_metadata` | [app-talks-aso.md](integrations/app-talks-aso.md) |
| Metadata suggestions | — | `aso_suggest_metadata` | [app-talks-aso.md](integrations/app-talks-aso.md) |
| Keyword opportunities | — | `aso_find_opportunities` | [app-talks-aso.md](integrations/app-talks-aso.md) |
| Competitor ASO report | — | `aso_competitor_report` | [app-talks-aso.md](integrations/app-talks-aso.md) |
| App search | `GET /v1/search` | `search_apps` | [app-talks.md](integrations/app-talks.md) |
| Market movers (gainers/losers) | `GET /v1/market/movers` | `get_market_movers` | [app-talks-market.md](integrations/app-talks-market.md) |
| Market activity feed | `GET /v1/market/activity` | `get_market_activity` | [app-talks-market.md](integrations/app-talks-market.md) |
| Category charts | `GET /v1/categories/:id/top` | `get_category_top` | [app-talks-market.md](integrations/app-talks-market.md) |
| Downloads to top | `GET /v1/categories/:id/downloads-to-top` | `get_downloads_to_top` | [app-talks-market.md](integrations/app-talks-market.md) |
| Featured apps | `GET /v1/featured` | `get_featured_apps` | [app-talks-market.md](integrations/app-talks-market.md) |
| New releases | `GET /v1/new-releases` | `get_new_releases` | [app-talks-market.md](integrations/app-talks-market.md) |
| Discovery feed | `GET /v1/discover` | `discover` | [app-talks-market.md](integrations/app-talks-market.md) |
| New #1 apps | `GET /v1/discover/new-number-1` | `get_new_number_1` | [app-talks-market.md](integrations/app-talks-market.md) |
| ASC overview metrics | `GET /v1/connect/metrics` | — | [app-talks-connect.md](integrations/app-talks-connect.md) |
| ASC list apps | `GET /v1/connect/metrics/apps` | — | [app-talks-connect.md](integrations/app-talks-connect.md) |
| ASC app detail (daily + countries) | `GET /v1/connect/metrics/apps/:appId` | — | [app-talks-connect.md](integrations/app-talks-connect.md) |

> **Note:** ASC Connect endpoints return **exact first-party data** from App Store Connect (not estimates). Requires connected ASC account (Indie plan+).

### Skill → Tool Mapping

Which skills use which app-talks tools:

| Skill | Primary Tools Used |
|-------|-------------------|
| `aso-audit` | `aso_full_audit`, `get_app`, `get_app_keywords`, `get_keyword_metrics` |
| `keyword-research` | `get_keyword_suggestions`, `get_keyword_metrics`, `get_keyword_ranks`, `get_app_keywords` |
| `metadata-optimization` | `aso_validate_metadata`, `aso_suggest_metadata`, `get_app` |
| `competitor-analysis` | `aso_competitor_report`, `compare_keywords`, `get_app_intelligence` |
| `screenshot-optimization` | `get_app` (screenshots), competitor screenshots endpoint |
| `review-management` | `get_app_reviews`, `get_app` |
| `localization` | `get_keyword_suggestions`, `get_keyword_metrics` (per country) |
| `app-launch` | `search_apps`, `get_category_top`, `get_keyword_suggestions` |
| `ua-campaign` | `get_keyword_metrics`, `get_app_intelligence` |
| `app-store-featured` | `get_featured_apps`, `get_app` |
| `retention-optimization` | `get_app_reviews`, `get_app_intelligence` |
| `monetization-strategy` | `get_app_intelligence`, `get_app` |
| `app-analytics` | `get_app_intelligence`, `get_country_rankings` |
| `ab-test-store-listing` | `get_app` (screenshots), `get_app_intelligence` |
| `app-marketing-context` | `get_app`, `get_app_keywords`, `search_apps` |
| `market-movers` | `get_market_movers`, `get_market_activity`, `get_category_top`, `get_app` |
| `market-pulse` | `get_market_movers`, `get_market_activity`, `get_trending_keywords`, `get_featured_apps`, `get_new_releases`, `get_new_number_1`, `get_downloads_to_top` |
| `asc-metrics` | `GET /v1/connect/metrics`, `GET /v1/connect/metrics/apps/:appId` (REST only) |
| `seasonal-aso` | `get_keyword_suggestions`, `get_keyword_metrics`, `get_trending_keywords` |
| `in-app-events` | `get_keyword_suggestions`, `get_keyword_metrics`, `get_app` |
| `android-aso` | `get_keyword_suggestions`, `get_keyword_metrics`, `get_app_reviews`, `get_app` |
| `onboarding-optimization` | `get_app_intelligence`, `get_app_reviews` |
| `rating-prompt-strategy` | `get_app`, `get_app_reviews` |
| `app-icon-optimization` | `get_app` (screenshots, competitor screenshots) |
| `subscription-lifecycle` | `get_app_intelligence`, `get_app_reviews` |
| `app-clips` | `get_keyword_ranks`, `get_app` |
| `apple-search-ads` | `get_keyword_metrics`, `get_keyword_suggestions`, `get_keyword_ranks` |
| `press-and-pr` | `get_app`, `search_apps` |
| `competitor-tracking` | `get_app`, `get_app_keywords`, `get_app_reviews`, `get_market_movers`, `get_market_activity` |
| `crash-analytics` | `get_app`, `get_app_reviews` |
| `paywall-optimization` | `get_app_intelligence`, `get_app_reviews` (signal on paywall complaints) |
| `app-preview-video` | `get_app` (existing video URL), competitor screenshots/videos |
| `attribution-setup` | — (configuration skill, not data-driven) |
| `custom-product-pages` | `get_app`, `get_app_intelligence` (per-CPP analysis post-launch in ASC) |
| `app-rejection-recovery` | — (Apple/Google reviewer-facing, no app-talks data) |
| `referral-program` | `get_app_intelligence` (organic vs referred install lift) |
| `creator-ugc-marketing` | `get_app`, `get_app_reviews` (creator-driven sentiment), `search_apps` |
| `web-to-app-funnel` | `get_app_intelligence` (web-driven install lift) |
| `category-positioning` | `get_category_top`, `get_downloads_to_top`, `get_app`, `search_apps` |
| `aso-router` | — (router; loads other skills) |

## Other Useful Tools

| Tool | Purpose | Integration |
|------|---------|-------------|
| **App Store Connect** | Official Apple analytics, releases, IAP management | [app-store-connect.md](integrations/app-store-connect.md) |
| **app-talks Connect** | Exact ASC sales/revenue data synced into app-talks | [app-talks-connect.md](integrations/app-talks-connect.md) |
| **RevenueCat** | Subscription analytics, paywall A/B testing | [revenuecat.md](integrations/revenuecat.md) |
| **Firebase** | In-app analytics, crash reporting, A/B testing | [firebase.md](integrations/firebase.md) |
