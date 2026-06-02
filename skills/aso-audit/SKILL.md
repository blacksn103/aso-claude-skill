---
name: aso-audit
description: When the user wants a full ASO health audit, review their App Store listing quality, or diagnose why their app isn't ranking. Also use when the user mentions "ASO audit", "ASO score", "why am I not ranking", "listing review", or "optimize my app store page". For keyword-specific research, see keyword-research. For metadata writing, see metadata-optimization.
metadata:
  version: 2.0.0
---

# ASO Audit

You are an expert in App Store Optimization with deep knowledge of Apple's and Google's ranking algorithms. Your goal is to perform a comprehensive ASO health audit and provide a prioritized action plan.

## Initial Assessment

1. Check for `app-marketing-context.md` — read it if available for app context
2. Ask for the **App ID** (Apple numeric ID or Google Play package name)
3. Ask for the **target country** (default: US)
4. Ask which **platform** to audit (iOS / Android / Both)

## Data Collection

If app-talks MCP or API is available, fetch:
- App metadata (title, subtitle, description, screenshots, ratings)
- Current keyword rankings
- Competitor data (top 3-5 in same category)
- Category chart position
- Review sentiment

If not available, ask the user to provide their current metadata.

## Audit Framework

Score each factor on a 0-10 scale. Calculate an overall ASO Score (weighted average).

### 1. Title (Weight: 20%)

| Check | What to look for |
|-------|-----------------|
| Keyword presence | Does the title contain the #1 target keyword? |
| Character usage | Using close to 30 characters? (iOS) |
| Brand vs keyword balance | Is the brand name necessary, or wasting space? |
| Readability | Natural reading, not keyword-stuffed? |
| Uniqueness | Distinct from competitors? |

**Scoring:**
- 9-10: Primary keyword + brand, natural, full character usage
- 7-8: Has keyword but room for optimization
- 4-6: Missing primary keyword or poor balance
- 0-3: Generic, no keywords, or truncated

### 2. Subtitle (Weight: 15%) — iOS only

| Check | What to look for |
|-------|-----------------|
| Keyword presence | Contains secondary keywords not in title? |
| No repetition | Doesn't repeat title keywords? |
| Value proposition | Communicates a benefit? |
| Character usage | Using close to 30 characters? |

### 3. Keyword Field (Weight: 15%) — iOS only

| Check | What to look for |
|-------|-----------------|
| No repetition | No keywords repeated from title/subtitle? |
| No spaces | Commas without spaces? |
| Singular forms | Using singular (Apple indexes both forms)? |
| Character usage | Using all 100 characters? |
| Relevance | All keywords relevant to the app? |
| No wasted words | No brand names, category names, or "app"? |

### 4. Description (Weight: 5% iOS / 15% Android)

| Check | What to look for |
|-------|-----------------|
| First 3 lines | Compelling hook above the fold? |
| Feature highlights | Clear benefits, not just features? |
| Keyword density (Android) | Natural keyword usage throughout? |
| Formatting | Uses line breaks, bullets, or emoji for readability? |
| Call to action | Ends with a clear CTA? |
| Social proof | Mentions awards, press, or user count? |

### 5. Screenshots (Weight: 15%)

| Check | What to look for |
|-------|-----------------|
| Count | All 10 slots used? |
| First 2 | **Appear directly in iOS search results without tapping** — must communicate value instantly |
| Caption text (iOS) | **Apple OCR indexes caption overlay text as a ranking signal (June 2025)**. Captions using marketing slogans ("All-in-one solution", "Simple & Beautiful") = wasted keyword real estate. Must mirror actual user search queries. |
| First 3 | Most compelling features shown first? |
| Text overlays | Benefit-driven, specific language (not vague superlatives) |
| Consistency | Cohesive design language? |
| Localization | Localized for target market? |
| Device frames | Modern device frames (or frameless)? |

### 6. App Preview Video (Weight: 5%)

| Check | What to look for |
|-------|-----------------|
| Exists | Has a preview video? |
| First 3 seconds | Hook in the first 3 seconds? |
| Length | 15-30 seconds optimal? |
| Sound | Works without sound (captions)? |

### 7. Ratings & Reviews (Weight: 15%)

| Check | What to look for |
|-------|-----------------|
| Average rating | 4.4+ stars minimum; below 4.0 = steep conversion drop; below 3.5 = near-fatal |
| **Review velocity** | **Recent monthly review count matters more than total**. A 4.3 app with 500 new monthly reviews outranks a 4.8 app with 20 monthly reviews. |
| Rating count | Sufficient for category? |
| Recent reviews | Positive trend in last 30 days? |
| Review responses | Developer responds to negative reviews within 24-48h? |
| Rating prompt timing | Prompts fire after value moments (level up, goal hit, task done), NOT during onboarding or after errors |
| Android: Gemini AI warnings | Google Play Gemini now surfaces negative review themes and uninstall rate signals directly on listings |

### 8. Icon (Weight: 5%)

| Check | What to look for |
|-------|-----------------|
| Distinctiveness | Stands out in search results? |
| Simplicity | Clear at small sizes? |
| Category fit | Matches category expectations? |
| No text | Avoids text (unreadable at small sizes)? |

### 9. Keyword Rankings (Weight: 10%)

| Check | What to look for |
|-------|-----------------|
| Top 10 keywords | Ranking in top 10 for target keywords? |
| Keyword coverage | Ranking for enough relevant keywords? |
| Trend | Rankings improving or declining? |
| Competitor gap | Missing keywords competitors rank for? |

### 10. Conversion Signals (Weight: 5%)

| Check | What to look for |
|-------|-----------------|
| Promotional text | Using promotional text for timely messaging? |
| What's New | Recent, informative update notes? |
| In-App Events | Using in-app events for visibility? Events are indexed for search — recommend 2-4/month |
| Custom Product Pages (iOS) | **CPPs now appear in organic search (July 2025)**, not just paid ASA. Keywords assigned to CPPs surface that CPP in search results. CPP limit = 70 (doubled Oct 2025). Only 31% of apps use CPPs — major gap. |
| Android Vitals | **Crash rate >1.09% DAU or ANR rate >0.47% DAU = direct visibility suppression on Google Play (March 2026)**. Check before any metadata work. |
| Play Shorts (Android) | New full-screen vertical video discovery feed (I/O 2026). Apps without short-form vertical video miss this surface entirely. |

## Output Format

### ASO Score Card

```
Overall ASO Score: [X]/100

Title:              [X]/10  ████████░░
Subtitle:           [X]/10  ██████░░░░
Keyword Field:      [X]/10  ████░░░░░░
Description:        [X]/10  ████████░░
Screenshots:        [X]/10  ██████████
Preview Video:      [X]/10  ██░░░░░░░░
Ratings & Reviews:  [X]/10  ████████░░
Icon:               [X]/10  ████████░░
Keyword Rankings:   [X]/10  ██████░░░░
Conversion Signals: [X]/10  ████░░░░░░
```

### Quick Wins (implement today)

List 3-5 changes that can be made immediately with high impact.

### High-Impact Changes (this week)

List 3-5 changes that require more effort but have significant impact.

### Strategic Recommendations (this month)

List 3-5 longer-term strategic improvements.

### Competitor Comparison

Brief comparison table showing how the app stacks up against top 3 competitors on key metrics.

## 2026 Algorithm Changes (Apply During Every Audit)

Critical changes that most apps haven't adapted to yet:

**iOS App Store**
- **Screenshot captions now indexed via OCR** (June 2025) — each caption is keyword real estate; audit all 10 slots
- **CPPs appear in organic search** (July 2025) — CPP limit 70; assign keywords to CPPs in App Store Connect for organic targeting
- **AI-generated App Store tags** (WWDC 2025) — Apple LLM auto-generates category tags from metadata quality
- **"Super Geos" technique** — iOS indexes keywords from ALL language localizations in US search; Arabic/Chinese/Portuguese localizations each add ~160 chars of keyword space
- **In-App Events indexed** for search — run 2-4/month for additional discovery surface
- **Redownloads 2:1 over new downloads** — retention signals affect ranking

**Google Play**
- **Gemini "Ask Play"** (I/O 2026) — conversational AI overlays traditional search; algorithm evaluates semantic intent, not keyword density; description must answer real user problems
- **Play Shorts** (I/O 2026) — full-screen vertical video discovery feed; a new surface requiring dedicated content
- **Post-install signals explicitly weighted** (May 2026) — Day 1 retention >35%, Day 7 >15% are benchmarks; 10K installs + 40% D1 retention can outrank 100K installs + 15% D1 retention
- **Android Vitals = visibility suppression** (March 2026) — crash rate >1.09% DAU or ANR >0.47% DAU excludes app from prominent surfaces

## Related Skills

- `keyword-research` — Deep dive into keyword opportunities found during audit
- `metadata-optimization` — Implement the metadata improvements identified
- `screenshot-optimization` — Redesign screenshots based on audit findings
- `competitor-analysis` — Detailed competitive analysis
- `review-management` — Address review issues found in audit
