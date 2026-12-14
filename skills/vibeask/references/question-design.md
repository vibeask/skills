# Question design checklist

A VibeAsk question is worth its prepaid spend only when players can answer it fairly. Draft the question before calling `study_template`, and inspect every warning returned by `study_template`, `study_estimate`, and `study_create`. Warnings are advisory — they do not block creation — but each one flags a way the answers can mislead your decision.

## One decision per Study

- **Pick one concrete decision:** which store capsule, which title screen, which HUD layout. If you have three candidates, test the two you cannot choose between, or run a second Study.
- **One question, one sentence:** `"Which is clearer, and is the font too small?"` asks two things, so you cannot tell which part a player's reason answers (`question_double_barreled`).
- **Ask an open question:** `"Which of these makes you want to play, and why?"` yields actionable reasons; `"Do you like B?"` yields only yes/no (`question_closed_question`).
- **Match stimulus count:** on a single screen, ask about that screen (`question_comparative_single_stimulus` warns when a single-screen question asks "which is better").
- **Name the judgment criterion:** `"Which one is better?"`, `"Which do you like more?"`, or `"What do you think?"` lets every player judge something different (`question_vague_criterion`). Name the one criterion that matters now: easier to read at a glance, makes you want to play, or communicates the game's genre clearly.

## Controlled A/B captures

- **Change one thing between A and B:** color palette, layout, title typography, or HUD placement. When multiple things change at once, the winning pick cannot tell you which change caused it.
- **Same resolution, aspect ratio, and game state:** a sharper, larger, or busier screenshot can win for that reason alone. Watch for dimension warnings:
  - `materials_aspect_ratio_differs`: A and B have very different shapes (for example square vs. widescreen, or portrait vs. landscape).
  - `materials_size_differs`: one image has at most a quarter of the other's pixel area.
  - `ab_dimensions_differ`: the two images do not match in pixel dimensions.
  Recapture both versions at the same size unless size or aspect ratio is the variable under test.
- **Keep everything else constant:** same placeholder text, same build, and no debug HUD or mouse cursor visible on only one screen.

## Neutral wording

- **Never reveal which version is new, old, or preferred:** `"We redesigned the logo — which do you prefer?"` biases the pick (`question_variant_revealed`). Keep option labels and alt text neutral too — no `new`, `old`, `v2`, `current`, or `ours` (`option_variant_identity`).
- **Avoid leading phrasing:** no `"Isn't B cleaner?"`, `"how much better is"`, or `"don't you agree"` (`question_leading_phrase`).
- **Never refer to side or letter:** players see A and B in a shuffled order, so `"the left one"` or `"option A"` points to different images for different players (`question_position_label`). Refer to a visible feature instead (for example `"the screen with the health bar at the top"`).
- **Match screen language:** write the question in the language shown on the screens (`question_language_mismatch` flags disagreement between the language tag and question text).

## Scope limits to state upfront

Tell the user before drafting if their goal falls outside what a screen or short-clip Study can answer:
- Long-session pacing, retention, or full-game feel
- Forecasts of clicks, wishlists, conversion rates, or sales
- Statistically significant large-panel surveys
- Answers restricted strictly to a custom player niche

Before quoting, summarize in 2–3 lines: what the question asks, what differs between A and B, the player count, and any warning you intentionally kept and why.
