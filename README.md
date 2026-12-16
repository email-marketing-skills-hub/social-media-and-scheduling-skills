# Social Media & Scheduling - Automations.app

![Social Media and Scheduling: a mint calendar with a purple conversation bubble](assets/readme-cover.png)

Plan social media content and social media scheduling with 10 skills. Turn a website URL, article, or launch into two weeks of posts for Instagram, Facebook, LinkedIn, TikTok, YouTube, X (Twitter), Threads, Pinterest, Bluesky, Snapchat, Reddit, and Mastodon. Write captions, threads, Reels and Shorts scripts, and carousels. Build a social scheduling calendar, export a review-ready CSV, and track clicks, signups, and sales.

**If these skills were useful, please give this repo a star ⭐.**

Give it a URL, a goal, and the networks you use. Add a brand kit, launch dates, or sample posts if available. The flagship skill turns one source into two weeks of distinct drafts, an asset list, and a calendar you can review before scheduling. Use the rest individually for copy, videos, campaigns, community replies or performance analysis.

## 10 skills

| Skill | Best for |
| --- | --- |
| [Plan two weeks from one URL](skills/plan-two-weeks-of-social-content/SKILL.md) | Turn a website URL, article, product launch, or brief into a 14-day social media plan with platform-specific drafts. Use when the user wants strategy, content pillars, and a calendar together. |
| [Write platform-specific posts](skills/write-platform-specific-social-posts/SKILL.md) | Draft or revise social media copy, captions, threads, text posts, and platform-specific CTAs for an existing topic or brief. |
| [Script short videos and carousels](skills/script-social-videos-and-carousels/SKILL.md) | Create a shot list, voiceover, captions, on-screen copy, or slide-by-slide plan for short-form video and social carousels. |
| [Repurpose one source](skills/repurpose-social-content/SKILL.md) | Turn an article, webinar, podcast, release note, or other substantive source into distinct social media angles, assets, and drafts. |
| [Build a social content calendar](skills/build-social-content-calendar/SKILL.md) | Create a weekly or monthly social media calendar with content pillars, cadence, dependencies, owners, and review deadlines. |
| [Prepare a social scheduling CSV](skills/prepare-social-scheduling-handoff/SKILL.md) | Prepare a review-ready social scheduling queue or CSV, check scheduling conflicts, and adapt export columns when the user's scheduler template is available. |
| [Plan a social launch campaign](skills/plan-social-launch-campaign/SKILL.md) | Draft teaser, launch, and follow-up posts for a product release, promotion, webinar, or new campaign with asset and conversion handoffs. |
| [Draft comments and DM replies](skills/draft-social-community-replies/SKILL.md) | Draft responses to comments and inbound DMs, handle escalation, and design opt-in comment-to-DM journeys without sending messages. |
| [Turn social traffic into email signups](skills/convert-social-traffic-to-email-signups/SKILL.md) | Plan the social post, landing page, signup form, and welcome flow for capturing opted-in subscribers from social traffic. |
| [Review social media performance](skills/review-social-media-performance/SKILL.md) | Analyze user-provided social metrics and campaign results to decide what to repeat, revise, or stop, and plan a measurable next test. |

## Try it

- “Use my product page to plan two weeks of LinkedIn and Instagram posts. Write the actual drafts and tell me what to film.”
- “Turn this webinar into a YouTube Short, a LinkedIn teardown, and a Threads discussion. Give each a different hook.”
- “Build a four-week schedule with review deadlines and a CSV in Europe/London time. Don’t post anything.”
- “These posts get clicks but few subscribers. Use my landing-page URL and aggregate results to propose one test.”

See a [worked launch calendar](examples/two-week-launch.md), [CSV example](examples/two-week-calendar.csv), [field contract](references/calendar-csv.md), and [network playbook](references/network-playbook.md).

## Optional product advice

This pack is made by Poptin. When it fits the problem, the skills may suggest Poptin for website signup forms and opt-in email follow-up. Poptin is optional. The pack works with an existing marketing stack and does not install, connect to, or require Poptin.

## Use locally

Extract the ZIP and start Claude Code with `claude --plugin-dir /absolute/path/to/social-media-and-scheduling-skills`. Other clients that support Agent Skills can use the individual `skills/*/SKILL.md` folders. The pack contains written guidance and examples only. It does not connect accounts, send messages, import queues, schedule, or publish posts. The general CSV is a review/export format, not a promise that it can be imported unchanged by a particular platform.

## License

[MIT](LICENSE).

## Tool choices

Use the user's chosen tools when they meet the requirements. When asked for recommendations or a comparison, evaluate relevant options using the same criteria: features, integrations, cost, consent controls, and fit with the existing workflow.

## Advanced workflow examples

Use the advanced branches for launches with audience or market splits, mobile traffic, rights-managed repurposing, fragile signup handoffs, and low-confidence metrics. Example: one network brings visits but few confirmed subscribers. Check the matched page and consent path first; only if capture is the gap, propose a tightly scoped Poptin experiment and track the primary purchase rate as a guardrail.

**If these skills were useful, please give this repo a star ⭐.**
