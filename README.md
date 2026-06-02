# Marketing Funnel Stage Quiz — Kseniia Kalashnikova

Interactive funnel diagnostic with gated PDF download.

## User flow
1. Intro screen with funnel diagram
2. 7 questions across 5 funnel stages (Awareness → Retention)
3. Result screen — funnel health map, symptoms, fixes, score breakdown
4. Email gate — user enters email to unlock PDF
5. 3-page PDF report generates client-side (no server needed)
6. Post-download CTA based on result type

## 5 result types
| Stage | Leak pattern |
|---|---|
| Awareness | Not enough people finding the business |
| Interest | Visitors don't engage or take a next step |
| Consideration | Prospects stall during evaluation |
| Decision | Warm leads don't convert to paid |
| Retention | Clients leave without returning or referring |

## Deploy to Vercel
1. Push to GitHub
2. vercel.com → New Project → Import repo
3. Deploy (static, no config needed)

## Before publishing — replace placeholders
| Placeholder | Replace with |
|---|---|
| `#strategy-sprint` | Strategy Sprint booking URL |
| `#done-with-you` | Done-With-You programme URL |
| `#strategy` | Marketing Strategy page URL |
| `#funnel-build` | Full Funnel Build page URL |
| `#playbook` | Marketing Playbook URL |

## Email collection
Currently the email is captured client-side only (used to personalise the PDF).
To send it to your email list: replace the `handleDownload()` function's email capture
with a fetch() POST to your Mailchimp/Kit/ActiveCampaign API endpoint before generating the PDF.
