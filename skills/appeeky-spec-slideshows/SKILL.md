---
name: appeeky-spec-slideshows
description: Make, test and learn from TikTok photo slideshows and Instagram carousels in an Appeeky Spec repo with open-slideshow (appeeky/social/slides/). Use when asked for a slideshow or carousel, what to post as a slideshow, slideshow ideas from comments or reviews, a hook test, part 2 of a series, the same slideshow in another store language, posting a winner again, showing the app's screenshots in a slideshow, a preview or video of one, or how past slideshows did (`social slideshow`). Slideshows go out as social drafts through a pull request; for the draft and send rules see appeeky-spec-social.
metadata:
  version: 1.0.0
---

# Slideshows with Appeeky Spec and open-slideshow

open-slideshow is a free tool that renders and checks slides on this machine; you write the words. Run from this repo, it works in Spec mode: it reads the brand, listing, accounts, posts, reviews, comments and screenshots from `appeeky/`, writes decks under `appeeky/social/slides/`, and publishes as a Spec draft. It never edits Spec's own files.

## Setup, once

`npx -y @appeeky/open-slideshow agent claude` (or `codex`, `cursor`) installs its skill and the MCP server (`npx -y @appeeky/open-slideshow mcp`). Its own skill holds the details of every tool; this one says how they fit a Spec repo. Its `guide` tool returns a topic (results, series, screenshots, video, ideas, review…) when you need one.

Brand facts the playbook does not hold (tone, words to avoid, call to action) go in `appeeky/social/slides/open-slideshow.yaml` through its `brand_set`. Facts that belong in `appeeky/playbook.md`: suggest the change to the user instead.

## Start from what is there

```bash
appeeky-spec social pull                 # accounts, posts and their numbers, comments (APPEEKY_API_KEY)
appeeky-spec social slideshow --json     # decks, their drafts, series, hook tests, views, the idea queue
```

Then, with open-slideshow's tools: `results_sync` (numbers of sent drafts from `posts.jsonl` into each deck) and `insights` (which templates, themes, hook kinds and posting times beat the usual post). `brand_context` includes both. Say how many decks a pattern rests on; five is a hint, not a rule.

## Choosing the next slideshow

In this order of evidence:

1. **A question people asked.** `ideas_collect` fills `appeeky/social/slides/ideas.yaml` from `appeeky/social/comments.jsonl` (questions), `appeeky/reviews/` (wishes and praise, never complaints), the listing's feature lines in `appeeky/store/` and wins in the playbook. `ideas_list` shows them. Make the deck with `idea: <id>`.
2. **A deck that did well.** Part 2 (`series_next`), the same deck for another store language (`deck_translate`), or the same deck again after 30 days with a new hook (`deck_repost`).
3. **Two hooks you cannot choose between.** `hook_test` (below).
4. **A topic from the user or a channel**, checked against `viral_search` when they have an Appeeky key.

A review's wish is not a feature: check the listing and the playbook before a slide says the app does something. Never quote a reviewer or commenter on a slide without the owner's yes, and never with their name.

## Making it

- Templates: `templates_list`. `how-to` and every template's app ending take a `screenshot` slide: `app_screenshots` imports the app's screens from `appeeky/screenshots/` (the store's main language first; `locale` for another).
- Render with `deck_render` (`safe_zones: true` shows TikTok's buttons and caption over the slides) and look at every slide. Fix `tiktok-ui`, `photo-contrast` and `small-text` warnings before the draft.
- `deck_preview` writes `renders/preview.html` and, with `gif`, `renders/preview.gif`. Put the GIF in the pull request description so the reviewer sees the slideshow, not a list of files.
- `deck_video` makes `renders/video.mp4` for Reels or Shorts (needs ffmpeg): a separate draft with that file as its only `media:`.
- Images with an unknown license cannot be published. Record a license only from what the user says (`image_license`).

## Sending it through Spec

`deck_publish` with the `spec-draft` provider writes `appeeky/social/drafts/<deck>.yaml`: slides as repo files in `media:`, caption as `text`, `tiktok.title`, credits in `why`. Then, as for every post (appeeky-spec-social):

1. Add `disclosure: own_brand` when it promotes the app; set `when` if it should wait.
2. `appeeky-spec social check --json` until no issues.
3. Commit the deck folder (`deck.yaml`, `renders/`) with the draft and open the pull request. `social push` uploads the slides and sends it after the merge, and writes `postId` into the draft.

Never publish a slideshow straight from open-slideshow in a Spec repo, and never with `appeeky` or `postiz` there: it goes through the draft and the review.

## Hook tests

`hook_test { id, hooks, spread_days }` copies a deck once per hook; only the cover changes. Publish each variant as its own spec-draft with a different `when` (`spread_days` sets them), never two variants on one account the same day. After `social pull` and `results_sync`, `insights` calls a winner once each variant has 300+ views and one has 1.2× the next. Use the winning hook's kind for the next decks and note it in the brief.

## Series, languages, reposts

- `series_next` keeps the look and accounts and labels the cover "Part 2/3". Part 1 gets its label too: render it again if it was not sent yet. Post parts one to three days apart.
- `deck_translate` for a store language in `appeeky/store/` (`brand_context` lists them): same slides and photos, rewritten hook, caption and hashtags in that language, and the account for that language in `accounts`. Render it: some languages run long.
- `deck_repost` needs 30 days since the post and a hook nobody has seen; `insights` lists candidates.

## Brand kit

`brand_kit` proposes colours, fonts and the logo from the app's website (the App Store seller site when no url is given) and colours named in the playbook. Show the proposal; `apply` saves it in open-slideshow's settings only.

## In the weekly review

The social specialist reads `social slideshow --json` and proposes at most one slideshow: the topic, the evidence (an idea id, a deck that did well, a hook test result), the hook and the slide count. Making it is the user's call.
