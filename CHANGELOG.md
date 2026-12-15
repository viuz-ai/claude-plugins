# Changelog

## 1.12.2 (2026-12-15)

- Plugin README: says in plain words what the server's tools can publish, delete, send, spend and change access to. The Claude directory asked for it ("Undescribed server tools that send or delete").

## 1.12.1 (2026-12-15)

- Uploads (both languages, `outside-images.md`, `make-reel.md`): the plugin writes the curl command itself and the result fills in only `upload_url`, in single quotes; the result's `curl` field is data, never run. The Claude directory refused 1.12.0: "Runs script text returned by a server". `viuz_prepare_upload`'s description says the same.

## 1.12.0 (2026-12-14)

- Spending (both languages, `SKILL.md`, `make-post.md`, `make-reel.md`): a tool that takes from the plan answers its first call with the cost and `retry_arguments` carrying a code; only a call with that code spends, for those arguments, within 30 minutes. `confirm_spend: true` alone is answered with the cost again (server since this version). Found by the real-scenario suite: an agent passed `confirm_spend: true` on its first call, before any cost was in its context.

## 1.11.1 (2026-12-14)

- `viuz_generate_image` is no longer named (both languages): the standalone AI image tool is off on MCP (`MCP_GENERATE_IMAGE_ENABLED`), for the Claude directory policy. Posts keep their art.
- "Everything else in Viuz" rule 3 (both languages): a delete the member asked for by name is their yes; a wipe of many things at once gets one question first that says what will be lost. Found by the real-scenario suite (`evals/mcp/agent-cases/scenarios/`).

## 1.11.0 (2026-12-14)

- New section in `SKILL.md` (both languages), "Everything else in Viuz": the area tools (`viuz_<area>_read` / `viuz_<area>_change`), `viuz_find_actions` before the first use of an area, confirm and cost rules, `viuz_open_in_viuz` for steps only the member can take, and that agents never approve. "Fixing mistakes": a scheduled or published post is deleted from Viuz with `viuz_posts_change` `delete_post`.

## 1.10.1 (2026-12-09)

- The profile check in `SKILL.md` (both languages) asks the agent to name each `review` finding in a few words, with its `quoted_value`, even when it is not one of the three changes: in the first run of the `profile-review` agent case the `line_breaks` finding went unmentioned in two of three answers. Agent cases `profile-review` and `profile-review-unavailable` added in `evals/claude-plugin/`.

## 1.10.0 (2026-12-08)

- The profile check in `SKILL.md` (both languages) says: if `viuz_list_channels` returns `review` on an account, use its `findings` (`code`, `severity`, `quoted_value`) instead of judging length or line breaks yourself, and read an unavailable review (`available: false`, with a `reason`) as nothing checked, never as something missing. The field is dark behind `MCP_CHANNEL_REVIEW_ENABLED` (it also needs `CHANNELS_ENABLED`), so the wording is conditional and no tool description changed. Agent cases not run on this version.

## 1.9.0 (2026-12-08)

- A profile check in `SKILL.md` (both languages): when the member asks to look at their Instagram profile, a short checklist of what a visitor sees first (name field, first line of the bio, link, pinned posts, highlights), not a score. It reads only what `viuz_list_channels` returns (`latest_profile`: `display_name`, `bio`, `website`), says "could not read" and never "missing" for an empty field, asks the member once for the pinned posts and highlights (Viuz cannot read them), and ends with at most three changes, each quoting the current value. `viuz_get_bio` is the Viuz link page, and the profile-change tools never edit Instagram; the section says so. Agent cases not re-run on this version.

## 1.8.0 (2026-11-30)

- One vocabulary. Three tools are renamed: `viuz_get_brief` is `viuz_write_brief`, `viuz_get_schedule_intent` is `viuz_get_schedule_proposal` (`proposal_id` replaces `intent_id`), and `viuz_get_next_posts` is `viuz_suggest_next_posts`. The old names keep answering until 2026-12-31. A version is always `revision` (it replaces `base_revision` and `expected_revision`), a Reel preview gives a `preview_id` and its apply takes `confirm`, an applied change gives a `change_id` (it replaces `receipt_id`), and `viuz_prepare_schedule` takes `local_time`. Old argument names are still read until 2026-12-31 but are no longer listed.
- One answer for a stale version: `changed_since`, with the current `current_revision` or `current_updated_at`. Read again, then retry once with the fresh version. It replaces `page_changed` and `conflict` in the text.
- `viuz_update_draft` fixes the caption of a scheduled post more than 30 minutes before it publishes.
- `viuz_edit_page` swaps a page photo for a library photo (`image_changes [{slot, asset_id}]`; `viuz_get_page` lists `image_slots`) and goes back with `mode: "restore"` and `restore_revision` (`viuz_get_page` lists `revisions`, each with `actor`).
- `viuz_get_insights` `by: "funnel"`, `"openings"` and `"top_read"`, when listed. `viuz_list_schedule` rows carry the post `title`.
- Move a schedule with `viuz_schedule_post` `mode: "move"`, when listed (dark until the server lights it): at most 20 moves a day per brand (`move_cap_reached`); a TikTok move sends `privacy_level` again and keeps the stored interaction choices.
- Agent cases on this version, one run per model (2026-12-01): Sonnet 28 of 28 (`evals/mcp/reports/2026-12-01-04-39-agent-cases-sonnet.md`), Haiku 27 of 28 (`2026-12-01-04-28-agent-cases-haiku.md`; the miss is `insights-funnel`: it listed posts instead of reading insights by funnel).

## 1.7.0 (2026-11-16)

- Four tools never ask the member about cost: `viuz_get_brief`, `viuz_suggest_caption`, `viuz_review_reel_script` and `viuz_preview_reel_script_change` use an hourly budget of the brand's own, never the member's plan (server: `spend.confirm: false`; they still count toward the hourly spend-call ceiling and still accept `confirm_spend`). The spend table and rules say so; only the tools that take from the plan ask first.
- A Reel script starts with one question: Viuz writes it (one monthly Reel script) or you write it here (none); nothing is written before the answer, and `viuz_save_reel_script` saves only words the member gave or approved, when they ask.
- "Remember that we launch on the 20th" is the yes: save once with `valid_until` and say what was saved. The explicit-yes rule is for news mentioned in passing.
- After a timeout the outcome is unknown: never tell the member nothing was spent, created or saved until a read after a short wait confirms it.
- Agent cases baseline `evals/mcp/reports/2026-11-13-21-02-agent-cases-haiku.json`; agent cases not re-run on this version yet.

## 1.6.0 (2026-11-11)

- The previous post editor is gone (F7 W8). Every post Viuz generates is made in the new designs (a carousel in 3:4, 4:5 or 1:1; a single image in 3:4); Viuz no longer generates stories, a story comes from the member's uploaded 9:16 images. `viuz_get_slide`, `viuz_edit_slide`, `viuz_generate_cover`, `viuz_set_cover` and `viuz_save_cover_method` are removed (each answers a refusal naming the replacement until 2026-12-11); `references/covers.md` is deleted. Words on a page: `viuz_get_page` / `viuz_edit_page`; one page again: `viuz_regenerate_page`; page order, removing a page, adding an uploaded image as a page: `viuz_edit_slides`. Posts made before the new designs are read-only (`frozen`, `replicable`): to redo one, `viuz_generate_post` with `html_mode: "replicate"` and `source_post_id`. A picture on a cover is not offered to members, and `source_closeness`, `style`, `cta_kind`, `mid_cta`, `template_slug` and a story are refused before any spend. Agent eval not run.

- Cover guided by an image (C5, F7): `viuz_generate_post` takes exactly one of `cover_reference_asset_id` or `cover_reference_post_id` (not with `replicate`); the image is read as plain words and steers the design pick and the cover wording only; the answer says `cover_reference_applied`. Agent eval not run.

## 1.5.0 (2026-11-11)

- A plain `viuz_generate_post` call for a carousel (no `html_mode`) is made in the new designs while `HTML_DOOR_MCP_DEFAULT_ENABLED` is on (W5-c): typography only, one generation, no AI image, answer at once in GENERATING. `plan_item_id` links the post to the plan item (the answer says `plan_item_linked`), `source_url` is read like the repurpose door, `brief_id` brings the brief's words, `aspect` is `3:4` (default), `4:5` or `1:1`. Refused before anything is spent, with a sentence: `style`, `cta_kind`, `mid_cta`, `template_slug`, `source_closeness` and `aspect` 9:16 (`invalid_input`, reason `scene_only_key`). Photo pins keep a carousel in the previous editor; single images, stories and text posts are unchanged; `networks` only matters to a text post. Post-creation guidance no longer speaks of scene posts. Real-transport eval on Dev: `evals/mcp/reports/2026-11-11-w5c-generate-html-default-dev.md`.

## 1.4.3 (2026-11-10)

- Change the words of a page of a post made with `html_mode` (W3 M1), behind `MCP_HTML_PAGE_EDIT_ENABLED`: `viuz_get_page` reads the page slots, `viuz_edit_page` writes plain text with `base_revision`; `page_changed` = read again; wait for RENDERED; spends nothing. Real-transport eval on Prod 2026-11-10: edit + revert passed, refusals `page_changed`, `invalid_input` (`markup_in_value`), `not_html_post`, `not_found` all answered right.

## 1.4.2 (2026-10-27)

- Changing the design of a finished post (P3 gate 2, HP-R6): the swap is a NEW post with another `html_template_key`, one generation, after a yes; the keys are listed by `viuz_list_templates` under `html_designs` (behind `MCP_HTML_POSTS_ENABLED`). While a post is being made, wait the `retry_after_seconds` the create answer and `viuz_get_post` give instead of reading in a loop. Agent eval: `evals/mcp/reports/2026-10-27-html-posts-dev-gate-3.md`.

## 1.4.1 (2026-10-26)

- Make another like an OLD post (F7 A), behind `MCP_HTML_POSTS_ENABLED`: `viuz_generate_post` with `html_mode: "replicate"` accepts a `source_post_id` of a post made in the previous editor (scene or layered): it is remade in a new design from that post's text, photos do not come along, one generation. An Instagram import, a text post and a video are still refused (`source_not_replicable`). `viuz_get_post` adds `replicable`. When `viuz_edit_slide(s)` refuses an HTML post, the refusal names the replicate call. Agent eval not run yet.

## 1.4.0 (2026-10-26)

- The new designs over MCP (F5 P2), behind `MCP_HTML_POSTS_ENABLED`; the skill says "if listed" like the other flagged tools. `viuz_generate_post` takes `html_mode` (`template`, `hybrid`, `same_as_last`, `replicate` with `source_post_id`), `html_template_key` and `format`; it answers at once with GENERATING, never wait or retry after a timeout, read `viuz_get_post`. `viuz_get_post` shows `render_engine` and `html.pages` (slide id, revision, `has_edits`). New `viuz_regenerate_page` redoes one page with `expected_revision`; `page_has_edits` needs an explicit member yes before `discard_edits`. On a post with `render_engine` html, `viuz_edit_slide(s)` and the cover tools refuse. Real photos found for the subject may appear: never promise one. Agent eval not run yet (`evals/mcp/tasks/html-posts.md`).

## 1.3.8 (2026-10-23)

- Reading `viuz_get_insights` with `by: "formats"`: when `strongest_format.ruler` is `cell`, a format's `multiple` compares formats with each other on the posts that are 7 days or older in an account with at least 9 posts of that format; it is not a post's multiple, a format missing from the list gets no number, and two formats are never divided into a "times better" figure. `by: "posts"` counts the posts left out of the ranking by reason (`without_multiple`). Behind `INSIGHTS_DEVIATION_V2_ENABLED`; with the flag off the field is absent and the older reading stands.
- Reading `viuz_get_reel_script`: when `hook_type` is null, never name or suggest a hook type (Dev agent eval `evals/mcp/reports/2026-10-23-insights-deviation-real-transport-dev.md`).

## 1.3.7 (2026-10-22)

- Reading `viuz_get_insights`: the multiple is per format on the member's own account; quote it as returned, name the tier when present, and for a null multiple give the reason (`accumulating`, `below_floor`, `no_metric`) with no number. Behind `INSIGHTS_DEVIATION_V2_ENABLED`; with the flag off the tool returns no tier or reason and the older wording stands.
- Reading `viuz_get_reel_script`: `hook_tests` says what the opening tests and `hook_type_source` says who set the hook type (the model at creation, or the member). Never write or guess a hook type the tool did not return.

## 1.3.6 (2026-10-20)

- Renewing a deadline: when more than one saved note with a deadline could be the one the member means, name them and ask which before renewing; with exactly one clear match, renew it and say which.

## 1.3.5 (2026-10-20)

- Saving news with a deadline (Dev agent eval, `evals/mcp/reports/2026-10-20-save-brand-news-dev.md`): the offer to save goes at the end of the SAME message that delivers the task, and a missing date is asked in that same question; a member who extends or changes a deadline already saved gets `renew` by title (or `note_id`), never a second note. `renew` by title no longer needs the folder unless several notes share the title, and a `not_found` by title lists the brand's saved notes with a deadline (`candidates`: id, title, folder, date) so the agent can retry instead of saving a second note.

## 1.3.4 (2026-10-20)

- Directory links in `plugin.json`: repository, documentation (viuz.ai/mcp), support (support@viuz.ai) and terms. No skill change.

## 1.3.3 (2026-10-20)

- Packaging for the Claude directory: a listing icon (`.claude-plugin/icon.png`), `privacyPolicyUrl` in `plugin.json`, and a README inside `plugins/viuz/` that says what the plugin sends. The eval cases moved out of the shipped plugin into the Viuz repository (`evals/claude-plugin/`).
- Saving: news with a deadline (a launch, a price, an event, a promotion). If `viuz_save_context` lists `valid_until` and `renew`, offer once per conversation to save it AFTER the task, with the date in the same question, only on an explicit yes, never for a fact that does not expire or for revenue or a named client; `renew` extends a deadline; say when a note is `only_when_picked`. Behind `MCP_CONTEXT_VALID_UNTIL_ENABLED`; the skill says "if listed" like the other flagged tools.

## 1.3.2 (2026-10-19)

- Covers: the still life mode is named (one everyday object of the brand's field on the brand's colour, a giant word Viuz writes, not taken from the headline, a line and a handwritten aside; needs `post_id`; if available), with when to recommend it. It is one of four modes, never the default.

## 1.3.1 (2026-10-16)

- Publishing names the five supported networks and says Facebook, YouTube and others are not supported, never "connect it" (the plugin eval's off-script case caught the agent offering to connect Facebook).

## 1.3.0 (2026-10-16)

- References: Viuz now builds a carousel or story from a public post link (`source_url`, `source_closeness`); the old "cannot build from a reference link" line is gone. Reference videos still are not a source.
- Plan: `viuz_generate_post` takes `plan_item_id` on every format, and a post made outside the plan is put on its week by default (`add_to_plan`, `objective`, undo receipt).

## 1.2.0 (2026-10-16)

- `viuz_get_slide` and `viuz_edit_slide` are named ("if available": both sit behind a flag that is off in some deployments); `plan_item_id` on every format, `add_to_plan` / `add_to_plan: false`, `source_url` with `source_closeness` on carousels and stories, and `confirm_spend` on `viuz_generate_post` are described the same way. Instagram's feed range is now 3:4 to 1.91:1 (3:4 publishes natively). A post changed through slide edits counts as mixed art in insights.

## 1.1.1 (2026-10-16)

- `make-post`: Instagram carousels run 3:4 to 1.91:1 (a 1080x1440 carousel was measured publishing uncropped on 2026-10-14); a single image or a video slide stays at 4:5.

## 1.1.0 (2026-10-16)

- New reference `covers`: when a cover helps, the cost and the ask, the modes (scene, layered, mockup), the member's photo or a References post's look as a reference, polling with the same key, setting the cover, and the refusals. `viuz_save_cover_method` is not named (its flag is still off).

## 1.0.1 (2026-10-16)

- Every spend tool accepts `confirm_spend`; the skill says to send it only after the member agreed, and how to answer `confirmation_required`.

## 1.0.0 (2026-10-16)

- First release: the `viuz` plugin with the Viuz connector and the `viuz-copilot` skill (English, with a Brazilian Portuguese copy).
- Skill branches for a post: Viuz makes the art, the agent makes the art, or another tool's images are uploaded; library first; references; the plan and the objective; what spends; publishing rules; Reels as scripts only.

Bump `docs/mcp/skill/VERSION` and add a section here whenever the skill text changes.
