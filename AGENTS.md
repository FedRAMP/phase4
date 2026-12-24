# FedRAMP 20x Phase 4

## Published sources

Follow the [Phase 4 sources guide](content/sources.md) for web and SI agents. Start with [llms.txt](https://www.fedramp.gov/20x/phase4/llms.txt), search [llms-full.txt](https://www.fedramp.gov/20x/phase4/llms-full.txt) across initiatives and cite the relevant published `index.md` page on fedramp.gov, such as [sources/index.md](https://www.fedramp.gov/20x/phase4/sources/index.md). Avoid scraping HTML or using raw GitHub files for published guidance. Use [FedRAMP/phase4](https://github.com/FedRAMP/phase4) for commits and pull requests. For a branch review, read the local files under `content/`.

Phase 4 covers 2027 pilots, rules in development and Rev5 Program Closeout.

- Commercial CSPs have three tracks, the 20x Class D Cloud-Hosted Pilot, 20x Self-Hosted and Hybrid-Hosted Rules development, and Rev5 Program Closeout. Check the closeout initiative and cohort for eligibility, deadlines and CR26 instructions.
- The Agency Cloud Use / CAMF Pilot and A-130 Class G Pilot are government-only. The first concerns agencies using cloud services and the second concerns agencies providing them.

For currently binding Consolidated Rules for 2026 (CR26), use the [CR26 source guide](https://www.fedramp.gov/2026/sources/) to select the applicable machine-readable rules. Check audience, certification type, class and effective date. Cite the rule ID and release. Use the [CR26 index](https://www.fedramp.gov/2026/llms.txt) for narrative guidance.

FedRAMP expects to formalize most new pilot rules in CR27, starting with `CR27.v01`. Track upcoming releases in [FedRAMP/rules](https://github.com/FedRAMP/rules). Pilot materials do not amend CR26. Preserve distinctions between proposals, pilot instructions and final requirements. Check [Class D rules](content/d/rules.md) for finalization and [CAMF participants](content/use/who.md) for the list pending in January 2027. The [sources guide](content/sources.md) links the feeds, sitemap and Public Notices NTC-0018, NTC-0019, NTC-0020, NTC-0023 and NTC-0024.

## Editing and verification

Edit `content/`, `zensical.toml` and `overrides/`. Zensical generates `html/` and `.cache/`. Keep this guidance and the sources page in sync as pilots change.

Give each page a unique, track-specific frontmatter title and a 120–160 character plain-text description identifying the audience and status. List the page once in navigation and once with a summary in the appropriate `llmstxt` section. Set short sidebar labels in `project.extra.nav_labels` so they do not override the title in `llms.txt`.

Run `zensical build --clean --strict` from the repository root. Check the rendered metadata, navigation, Markdown links and asset URLs, including both individual exports and `llms-full.txt`. Confirm the index covers all pages and the changelog feeds and sitemap still build.
