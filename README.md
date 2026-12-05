# AI Video Workflow — shot breakdown & rebuild

How I replicate the *format and structure* of reference videos with AI generation (original content only — no copied footage, scripts, or characters).

## Method
1. **Breakdown** — extract the reference, go frame by frame: shot size, camera movement, light, color, duration, transitions
2. **Prompt specs** — one English prompt per shot. House rules learned the hard way:
   - No dialogue, no narration — visuals only
   - Normal-speed action (explicitly ban slow motion; remove "dreamy" adjectives)
   - Locked-off camera unless the shot is an opener
3. **Generate** — Google Flow (Omni), 2 versions per shot, pick by thumbnail pass then full watch
4. **Edit** — 2.39:1 crop, straight cuts, 0.3s dissolves only across interior/exterior jumps, free-library score, fade in/out

## Case: Tibetan-plateau-style short (27s, 4 shots)
Prayer-flag reveal → girl running to the far distance → yurt interior with a bowl of hot milk → lone tree in wind. Full prompt set in `/prompts`.
