## How To Keep Your Users
**One-line thesis:** Cohort retention is the single best quantitative test of whether you've made something people want, and the only thing that matters is whether your cohort curves go flat — not how high they are.

**Key insights (3-6):**
- **Flatness, not height, is the only signal that matters, because a flat curve means you accumulate users instead of running on a churn treadmill.** David Lee's product-A-vs-B example: A starts higher but trends toward zero (you'll churn everyone), while B drops fast then flattens at ~20% — B is the real winner because it stably accumulates users every period.
- **A modest flat curve is enough to build a giant company.** Early Google Photos weekly cohorts dropped fast but flattened at 20-40% depending on country/device; "80% of my users leave immediately" sounds bad, but the flat 20% let him predict 6 weeks post-launch that they'd reach 20% of all humans — which happened (1B+, nearing 2B users four years later).
- **Measure cohorts properly: isolate by signup period, define an action correlated with real value, pick a time period matching intended usage.** Instagram = "viewed 3+ posts" (filters out people who open and immediately leave); Uber = "completed a ride"; Google Photos = "viewed a photo full screen." Daily for social/entertainment, weekly for utilities, quarterly/annual for travel (Airbnb).
- **It's easy to delude yourself, and your unconscious brain pushes you to.** At Bump, when investor meetings loomed, they widened weekly cohorts to monthly then quarterly to make curves look better — but Bump was meant for frequent use, so they were lying to themselves. Google+ counted anyone who clicked the red notification bell in Gmail as "active," inflating numbers while real retention was a lie.
- **"Is paying" is a deceptively bad action, because users stop using before they stop paying** (the un-cancelled Netflix subscription). Pair "is paying" AND "is an active user."

**Actionables (3-7):**
- Build cohort retention curves yourself from your logs via a script or Google Sheets first to develop intuition, then compare against your analytics tool — many tools secretly measure rolling/cumulative retention, not true separated cohorts.
- Pick your action using the rubric: imagine sitting next to a customer using your product — the thing in your head that tells you "this is a good, real user" is your action.
- Choose a time period that matches intended usage and resist widening it to look better.
- Graph cohorts three ways: triangle/count chart, normalized % triangle, and a line graph of curves; refresh every 1-2 weeks (not daily).
- When curves don't flatten, slice cohorts by country, device, customer size, or acquisition channel to find which segments retain — then fix product or acquisition accordingly.
- Improve retention by: improving the product (speed, latency, simpler flows, new use cases); acquiring better-matched users (Google Photos' Gen-Z marketing push brought users who had no life memories to reminisce on, so they churned); improving first-run onboarding/activation; building network effects.
- Aim for the Holy Grail: curves that don't just flatten but increase over time (the "layer cake" chart of thick old-cohort layers growing the top line).

**Counterintuitive / commonly-ignored point:** Founders obsess over the height of the retention number and quote a single point ("80% week-over-week retention") without knowing the numerator, denominator, or which week — but a high single point on a curve that's still sloping down means a dying product. Watch the shape of the whole curve, not one impressive number.

**Skip-worthy?** No — the definitive practical explainer on cohort retention with hard-won failure examples and an improvement playbook. Signal density 5/5.
