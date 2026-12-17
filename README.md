# State of AI Recommendations Index and AI Weather Drift Dataset (2026)

Open CC BY 4.0 empirical dataset measuring how major AI assistants cite sources when answering real buyer questions, and how sharply those citations drift day over day.

Published and maintained by [LLM Monster](https://llmmonster.com/) (Tevelis Limited).

## Key Verified Figures (2026-11-06 to 2026-11-23)

1. **10,128** real AI buyer-question answers measured across **50** multi-day audits.
2. **43,696** clickable source citations extracted across ChatGPT, Google AI Overviews, Google AI Mode, Gemini, Claude, Perplexity, and Grok.
3. **93.9%** of all cited links (**41,041** of **43,696**) point to third-party domains rather than the recommended company's own site (**6.1%**, **2,655** own-site citations).
4. **91.1%** of third-party citations (**37,369**) come from editorial articles, comparison listicles, and other company sites, followed by review and directory platforms (**5.8%**, **2,360**) and community discussions (**1.9%**, **783**).
5. **Google AI Overviews** showed the widest daily citation swing (**77.7** percentage-point span, drift score **95/100**, Storm), followed by **Gemini** (**45.0** pts, **93/100**, Storm) and **Google AI Mode** (**29.2** pts, **74/100**, Storm), while **Perplexity** stayed calmest (**0.0** pt span across 7 measured days, **38/100**, Breezy).

## Citation Rate by AI Assistant (Wilson 95% Confidence Intervals)

| AI Assistant | Answers Measured | Answers With Citations | 95% Confidence Interval |
| :--- | ---: | ---: | :--- |
| ChatGPT | 2,401 | 94.1% | 93.1% to 95.0% |
| Google AI Overviews | 2,096 | 89.1% | 87.7% to 90.4% |
| Google AI Mode | 2,234 | 85.1% | 83.6% to 86.6% |
| Gemini | 2,264 | 86.3% | 84.8% to 87.6% |
| Claude | 678 | 94.4% | 92.4% to 95.9% |
| Perplexity | 453 | 100.0% | 99.2% to 100.0% |
| Grok | 2 | 100.0% | Too few answers for an interval |

## Third-Party Citation Sources (41,041 Third-Party Citations)

| Source Category | Citations | Share of Third-Party Citations |
| :--- | ---: | ---: |
| Editorial articles, listicles and company sites | 37,369 | 91.1% |
| Review and directory platforms | 2,360 | 5.8% |
| Community and social discussions | 783 | 1.9% |
| Video and creator roundups | 245 | 0.6% |
| Government and academic | 146 | 0.4% |
| Encyclopedias and business registries | 138 | 0.3% |

## AI Weather Volatility Summary (57 Engine-Day Observations)

| AI Assistant | Days Measured | Citation Span | Latest Citation Rate | Drift Score | State |
| :--- | ---: | ---: | ---: | ---: | :--- |
| ChatGPT | 12 | 16.7 pts | 100.0% | 59/100 | Choppy |
| Google AI Overviews | 12 | 77.7 pts | 90.0% | 95/100 | Storm |
| Google AI Mode | 12 | 29.2 pts | 95.0% | 74/100 | Storm |
| Gemini | 12 | 45.0 pts | 95.0% | 93/100 | Storm |
| Claude | 11 | 20.0 pts | 100.0% | 63/100 | Choppy |
| Perplexity | 7 | 0.0 pts | 100.0% | 38/100 | Breezy |

## Files Included

1. `assistant_citation_rates.csv` (per-assistant answer counts, citation rates, and Wilson 95% confidence intervals).
2. `citation_source_categories.csv` (breakdown of all 41,041 third-party citations across 6 source categories).
3. `ai_weather_engine_summary.csv` (per-assistant volatility span, drift score, and weather state).
4. `ai_weather_daily_volatility.csv` (57 engine-day observations with daily answer count, citation rate, and day-over-day domain turnover percentage).
5. `state_of_ai_recommendations_2026.json` (combined machine-readable JSON snapshot with summary figures and provenance metadata).
6. `CITATION.cff`, `LICENSE`, `zenodo_metadata.json`, and `SHA256SUMS.txt`.

## Live Interactive Benchmark and Free Technical Tools

1. Live State of AI Recommendations Index: https://llmmonster.com/index/
2. Live AI Weather Report (daily model drift radar): https://llmmonster.com/ai-weather/
3. Free 15-second AI Visibility Check (how ChatGPT, Gemini, and Claude read your site, no email): https://llmmonster.com/ai-visibility/
4. Instant White-Label Agency PDF Brand Clone (0 per-seat fees, no login): https://llmmonster.com/agencies/try-your-brand/
5. Free site and AI answer audit (500+ technical checks, 9 live AI answers): https://llmmonster.com/scan/
6. Free Google Search Console Generative AI ZIP Viewer (client-side, zero uploads): https://llmmonster.com/tools/gsc-ai-report/
7. Free WebMCP Agent Check (robots.txt, llms.txt, Markdown, WebMCP manifests): https://llmmonster.com/agent-check/

## Attribution and License

Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). If you cite these numbers in reporting, research, or benchmarks, credit LLM Monster and link to https://llmmonster.com/index/.
