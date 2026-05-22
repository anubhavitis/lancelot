# Scratchpad

## Current Understanding
- Project name: Lancelot.
- Project location: /Users/anubhavitis/Documents/Lancelot.
- Goal: create a macOS menu bar lens app.
- Trigger: both global hotkey and menu bar click open the lens.
- Behavior: a small circular floating lens follows the cursor.
- Output: text inside the lens is translated live to English while moving.
- Constraint: use Apple Translate now, keep translation layer swappable for NLLB-200-distilled-600M later.
- Implementation target: native macOS.
- Distribution target: personal app; no user auth flow.
- Privacy target: on-device only.
- Minimum OS: macOS 15+.
- Default hotkey: Control + Command + L.
- Default lens diameter: 220px.
- Initial translation display: bubble below the lens.
- Desired future display: overlay translated English on top of the source text, effectively replacing non-English text visually.
- Live latency target: about 700ms after brief cursor movement pause.
- Activation behavior: hotkey/menu opens lens; Escape closes it.
- Settings: hardcoded MVP defaults, no settings UI.
- OCR cadence: continuous while lens is active.

## Why
- Make on-screen text translation fast without switching apps or manually selecting text.
- Keep architecture flexible so local model support can be added later without rewriting UI capture logic.

## Open Questions
- Whether continuous OCR needs throttling if CPU usage is too high.

## Decisions
- No app code created yet.
- Planning fact: Apple Translation framework can translate app-provided text; Vision OCR can recognize text from images.
- Best current capture direction: screen capture crop under the lens, then Vision OCR, then translation through an abstract translation service.
- Future NLLB support should plug into the same translation service interface.
- Initial UI will use below-lens bubble; overlay replacement is deferred.
- MVP does not include settings UI.
- Local Git repo requested for tracking the scratchpad.
