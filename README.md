# Waste Nudge

Treat a school as an experiment: measure waste, apply a behavioural nudge, and test whether it worked. Built for **Arbiter Hacks V1** (General Track and *Rethinking Waste* theme track).

**Problem and success measure.** Schools throw away food, paper and plastic every day, but waste campaigns rarely measure whether they work. Waste Nudge logs daily waste by stream, finds the biggest stream, suggests source-based nudges (defaults, feedback, social norms, reduced friction), and compares a baseline period with a post-nudge period using Welch's t-test and Cohen's d. Success = a statistically supported reduction in mean daily kg of waste.

**Features:** daily log by category, OLS trend and 5-day forecast, nudge matching, A/B test, CSV export. Data stay in the browser.

**Run it:** open `index.html`. No dependencies.

**Sources:** Thaler & Sunstein (2008) *Nudge*; Cialdini, Reno & Kallgren (1990) JPSP 58:1015; Schultz et al. (2007) Psychol Sci 18:429.

**Limits:** the example data are invented. The ML component is simple linear regression, not a trained model.

**AI disclosure:** the code was written with AI assistance (Claude); statistics were verified against SciPy.
