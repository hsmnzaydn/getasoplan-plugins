---
name: getasoplan-aso
description: Run a complete evidence-based App Store or Google Play optimization and audit through getasoplan MCP, including keyword research, localized metadata, genuine screenshots and creatives, app quality, ratings, acquisition and experiments. Use whenever asked to improve visibility, conversion, store listings, launch readiness or localized ASO.
---

# Complete store optimization

Use the authenticated getasoplan MCP server. Discover the connected tools and schemas first. Names below describe available capabilities, not permission to call an unsupported or disabled tool. If a tool or field is absent, report it and continue with supported work. Do not invent an endpoint, API permission, rank, search volume, competitor metric or success result.

## 1. Identify and baseline

- Use `apps_list` and `app_pull_store` / `localizations_get` to identify the exact application, store, current and draft version, actual country and store locale. Plan every explicitly targeted country/language pair; app UI language support is separate.
- Start with `aso_plan`. Repeat using identical targets and version; `detail=true` gives the complete coverage if supported. Follow next steps and gaps; `growthAudit` / `fullAsoReady` are separate from delivery readiness when the server supports them.
- Use `keyword_hunt`, `competitors_research`, `keyword_rank_measure` / `keyword_rank_read`. Inspect relevant search intent and genuine competitor overlap. UNAVAILABLE is no measurement, not a rank of zero. Do not claim precise store search volumes without a real source.
- Read available `analytics_apple_read` or `analytics_play_read` (country and traffic source), `analytics_play_installs` and dated store-change history. Record an actual pre-change baseline. Never set a publication timestamp for an unshipped draft. Compare equal periods after release, separating organic search, browse, paid and referrers. Use official current store guidance when interpreting ranking factors; practitioner anecdotes are hypotheses only.

## 2. Do the work the tools support

- Read live and draft data, check `aso_checks`, generate native copy using `generate_all`, review each field independently and save a local-only draft using `localizations_write`. Respect actual metadata limits and verify Unicode length/preflight. Validate all commercial, privacy and feature claims against the product. If a server returns a brief-only result, write the actual copy; don't treat the brief as finished copy.
- For Apple, read categories, assigned tags, accessibility declarations, promoted purchases, IAP localizations, event inventory, custom product pages/search keywords, featuring nominations, and PPO drafts (use the corresponding `apple_*_list`, `iap_list`, `events_list`, `custom_pages_list` and `custom_pages_keywords_list` tools when exposed). Prepare appropriate draft changes using the verified IDs and precise store tools.
- For Play, read all applicable listing languages, images, video, release notes, product listings, reviews and crash/ANR rates via the matching tools and `analytics_play_vitals`. Collect bulk analytics from connected reports. Use Console for a capability not exposed by this server (for example custom store listings and store listing experiments); don't confuse promotional content with custom listings.
- Read genuine reviews, sort recurring user problems and draft useful replies. Apple review summaries cannot prove a rating prompt. Verify the actual build/code before confirming the system review prompt or fixing app quality; never incentivize ratings, suppress dissatisfied users, generate fake reviews or buy installs.

## 3. Full visual inventory, not six phone screenshots alone

- Read `screenshots_list_draft_sets` and `apple_creative_assets_read` for each applicable Apple locale/version. Cover regular iPhone, supported iPad/Watch/other devices, iPhone Duo separately, Search Results and Product Page Header, and app previews where applicable.
- For Play use `play_images_read` for phone, each supported tablet size (7-inch and 10-inch separately), feature graphic, icon and other applicable device formats. Check video separately.
- Plan genuine captures using `screenshots_capture_plan`. The server does not run a simulator: request or obtain the actual device/emulator captures using the user's approved environment. Do not fabricate UI, imply unsupported UI localization or make false claims. Localize marketing overlays; use genuine localized UI captures where supported. Preserve source UI elsewhere and don't mirror captured pixels.
- Use `visual_brief`, `screenshots_generate` / `screenshots_localize` when applicable; a brief is not an image. Use supported image tools and approved genuine captures, review every image for dimensions, text, locale, legibility and culture. Use `images_upload_link` for externally made assets, with the exact kind and truthful adaptation status. Use the supported `aso_visual_review` / independent review gate before previewing a store upload. Upload only after owner approval, read back exact asset and locale. If feature graphic brief or any required canvas isn't supported, prepare it externally using the official specifications and upload only after approval.

## 4. Conversion and discovery surfaces

Check monetization localization and truthful pricing/trials, actual events, relevant featuring, promoted purchases, custom pages/keywords, icons, screenshots and videos. Prepare supported drafts with the owner’s real campaign or product evidence. Don't invent a seasonal event, feature, claim or campaign to fill a required slot. Optional-for-store-submission is not the same as verified full ASO coverage. Report each unresolved opportunity or an explicitly approved reason to defer.

Plan one controlled conversion experiment with meaningful hypothesis, control, variant, sample requirement, predefined metric and retention guardrail. Use available Apple PPO/visual experiment tools and Play Console for its experiments. Never infer a winner from an underpowered or uncontrolled change. Don't treat a scheduled experiment as measured uplift.

## 5. Approval and verification

- Make useful read-only and local draft progress without asking for routine per-language decisions. Reuse app-level reads and collect country-specific evidence. Ask once for a coherent, precise review covering the full set of proposed changes and any charges. Show old/new fields, visual previews, real target locale/version, operation and cost.
- Store-facing writes, experiments, replies, submissions, deletes and paid image generation require explicit owner approval for their scope. Use `dryRun=true`/preview where offered. Some existing tools write by default (such as `iap_localization_write` with `pushToStore=true`): explicitly choose a non-store preview or local-only mode until approved. Never turn a preview into a confirmed write automatically.
- After permission, execute only approved changes; verify readback. On uncertainty, read state before retrying. Never repeat an uncertain charge. Do not release or send to review unless specifically approved separately.
- State clearly what was read, generated, locally saved, uploaded, live, unverified or blocked. If growth audit evidence is supported, save actual dated observations with owner approval; never claim unavailable data reviewed. Only an owner-confirmed reason may waive a known applicable gap.
- Repeat at 7 and 28 days, using `aso_impact_report` if exposed, to compare rank, impressions, conversion, installs and retention. Store-ready is not ASO-complete, and ASO-complete does not guarantee growth.
