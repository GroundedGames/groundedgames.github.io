# Search deployment checklist

## Before publishing

- Confirm `https://idleiktah.com/` and `https://www.idleiktah.com/` use a permanent redirect directly to `https://grounded.games/idle_iktah.html` without an intermediate HTTP URL.
- Check the Idle Iktah JSON-LD with Schema.org Validator and Google Rich Results Test.
- Confirm `/robots.txt`, `/sitemap.xml`, `/idle_iktah.html`, `/idle_iktah`, `/final-forage`, and `/bloom-festival` return successfully after deployment.
- Confirm `/idle_iktah` identifies `https://grounded.games/idle_iktah.html` as canonical.
- Confirm the old event fallback links still open Idle Iktah on iOS when installed and show the fallback page when the app is not installed.

## Google

1. Verify `grounded.games` in Google Search Console.
2. Submit `https://grounded.games/sitemap.xml`.
3. Inspect `https://grounded.games/idle_iktah.html` and request indexing after this release.
4. Confirm Google selected the declared canonical URL.
5. Review search performance, including Google's reporting for appearances in generative AI features when available.

## Bing and IndexNow

1. Verify the site in Bing Webmaster Tools or import it from Google Search Console.
2. Submit `https://grounded.games/sitemap.xml`.
3. Configure IndexNow for materially added, changed, or removed URLs; do not submit unchanged URLs on every deployment.
4. Review Bing AI Performance for citations and grounding queries that lead to Idle Iktah.

## Referrals and recommendation benchmark

- Track visits whose referrer or campaign data includes `utm_source=chatgpt.com`.
- Once a month, run the prompts below in the same set of AI-search products and record the date, whether Idle Iktah appeared, its approximate position, its description, and cited sources.

| Prompt | Mentioned? | Position | Description accurate? | Sources cited | Notes |
| --- | --- | --- | --- | --- | --- |
| Recommend five good incremental RPGs. | | | | | |
| What should I play if I like Melvor Idle? | | | | | |
| What are the best idle RPGs on Android? | | | | | |
| Recommend an idle game with crafting and skills. | | | | | |
| What are some relaxing incremental games with offline progression? | | | | | |
| Recommend a RuneScape-style idle game. | | | | | |
| What idle games have fair monetization and substantial long-term progression? | | | | | |

Treat the benchmark as observation, not a prompt for manufactured mentions or repetitive keyword pages.
