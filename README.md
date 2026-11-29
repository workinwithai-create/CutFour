# CutFour

Four-bar cut desk for bedroom producers and AI-music finishers.

Loops stay fat and never break. Session players write four live bars that thin the pocket — kit dies, bass holds, half-time, stop-hit, nylon thin — so the next section can slam. Then it returns.

Live samples only. FluidR3 piano, upright, nylon, trumpet, violin, and acoustic kit from the PreEight bank, pinned to commit `d58301e4a494555f411a2afbc448b724136eee76`. No oscillators. Audio never leaves the tab.

Distinct from TagFour (last-line end tag), LiftTwo (two-bar pre-hook lift), PreEight (eight-bar pre-chorus), AfterHook, EndEight, LastHook, and the rest of the line.

## Form

1–4 pocket · 5–8 cut

## Play

* A · Pocket loop
* B · Pocket + cut
* 8 · Cut only

## Pricing recommendation

One-time **$19** on Gumroad (or $9 add-on inside Forge Pass $24/mo). This is a finite desk, not a recurring studio. Sell next to the other WorkinWithAI finishing desks. Do not subscribe it.

## License

MIT. Free to use. No license gate required for this MVP.

## Acceptance

- Lookahead scheduler on the AudioContext clock (LOOKAHEAD_MS = 25, SCHEDULE_AHEAD = 0.12).
- Live changes (recipe, mutes, BPM, chords) apply on the next step.
- WAV export via OfflineAudioContext, first downbeat at sample 0, length exact, tail folded, peak ≤ -1 dBFS, 48 kHz 16-bit stereo (24-bit preferred in full builds).
- MIDI export alongside.
- Samples pinned to SHA. Never @main or @gh-pages.
- Visibility change stops cleanly.
- Missing samples named in the UI.
