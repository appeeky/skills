# Appeeky skills

<img src="assets/cover.gif" alt="Animated pixel-art night sky over a hilltop: a puffin in a scarf hops between Grok, Claude Code, Codex and Cursor on the left and Gemini CLI, opencode, T3 Code and Zed on the right. Above them: Skills that teach your agent app growth, the install command and twelve of the skills, from listing and push to social, slideshows, ads and AI visibility." width="100%" />

Agent skills for [Appeeky Spec](https://spec.appeeky.com): they teach your coding agent (Claude Code, Codex, Cursor, Gemini CLI, opencode and the rest) how to grow an app from its repo.

```bash
npx skills add appeeky/skills
```

Then ask your agent: "Set up Appeeky Spec for this app."

Some things to ask once it is set up:

- "Which searches should we target next?"
- "Did last week's subtitle change work?"
- "Reply to the new one-star reviews."
- "Make a TikTok slideshow from the questions in our comments."
- "Run the weekly review and open the pull request."

| Skill | Use it for |
| --- | --- |
| `appeeky-spec` | Set up the spec and `doctor`, find gaps, edit, check and push listing changes |
| `appeeky-spec-targets` | Personas, keyword research and which searches to target |
| `appeeky-spec-localize` | A new language or country, and spare keyword space in secondary locales |
| `appeeky-spec-review` | Day-7/14 results, keep or revert, playbook, closing experiments |
| `appeeky-spec-cofounder` | The weekly review in any agent: read everything, one listing change, a brief and a pull request |
| `appeeky-spec-reviews` | Review themes with counts, replies drafted within each store's limit, sent after the merge |
| `appeeky-spec-competitors` | Finding competitors, reading their changes, what to do when one moves |
| `appeeky-spec-screenshots` | App Store screenshot sets, their sizes and counts, screenshot tests |
| `appeeky-spec-social` | Posts as files for every platform, `social check`, comments and replies |
| `appeeky-spec-slideshows` | Slideshows and carousels with open-slideshow: ideas from comments and reviews, hook tests, series, translations, results |
| `appeeky-spec-ugc` | Creator personas, video briefs, cost first, which hooks worked |
| `appeeky-spec-ads` | Apple Search Ads on your key, Meta and TikTok, paid searches that should be targets |
| `appeeky-spec-attribution` | Where installs and revenue come from: the SDK, smart links, `data pull` |
| `appeeky-spec-experiments` | Any experiment's hypothesis, metric and result; pricing tests |
| `appeeky-spec-visibility` | Whether AI assistants name your app and how to get named; the category chart rank |
| `appeeky-spec-seo` | The app's website: `seo check`, `llms.txt`, Search Console, Google ranks |
| `appeeky-spec-automation` | The GitHub workflows and their secrets, other CI, cron, the weekly routine, failed runs |
| `appeeky-spec-server` | Running it on a VM or container host: Docker, the `.env`, logs, updates |

Install one with `npx skills add appeeky/skills --skill appeeky-spec-server`.

## Slideshows

`appeeky-spec-slideshows` makes TikTok photo slideshows and Instagram carousels with [open-slideshow](https://github.com/appeeky/open-slideshow), a free tool that renders and checks the slides on your machine. Run from a Spec repo, it reads the brand, listing, reviews, comments and screenshots from `appeeky/`, and every slideshow goes out as a social draft through a pull request.

```bash
npx skills add appeeky/skills --skill appeeky-spec-slideshows
npx -y @appeeky/open-slideshow agent claude    # or codex, cursor: its tools and skill
npx @appeeky/spec social slideshow             # decks, their drafts, views and the idea queue
```

What your agent does with it:

| Ask | What happens |
| --- | --- |
| "What should our next slideshow be?" | Ideas from questions in comments, wishes in reviews and your listing's features (`ideas_collect`) |
| "Make it" | A deck in your brand, rendered and checked for TikTok's buttons, small text and busy photos |
| "Show the app in it" | A slide with your own screenshot from `appeeky/screenshots/` in a phone |
| "Test two hooks" | The same deck with two covers, sent as drafts on different days; a winner once each has 300+ views |
| "Part 2" / "the same in German" | The next part of a series, or the deck in another store language with the same photos |
| "What worked?" | After `social pull`, which templates, hooks and posting times beat your usual post |
| "Send it" | A draft in `appeeky/social/drafts/`, checked with `social check`; `social push` sends it after the merge |

These files are copied here automatically from Appeeky Spec, so they always match the CLI on npm (`@appeeky/spec`). Edits made here are overwritten by the next copy.
