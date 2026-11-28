# Standing preferences

## Video generation
- **Always generate every video at 720p.** Never use 480p, 1080p, 2K or 4K for videos unless the user asks for a different resolution in that specific request. This applies to every video tool and model (Higgsfield/Seedance, Kling, Runway, HeyGen, etc.).
- **Every video must be at least 30 seconds long.** Pick a model that supports 30s+ in one generation (e.g. Seedance 2.5, MAGI-2); if a model can't, say so and offer to combine clips. Only go shorter if the user asks for that specific video.
- Quote the credit cost and get the user's OK before spending credits.

## Voices
- **Both Roman Sterling and Kova Bleu are British** and must always sound British, speaking and singing. Never let them sound American.
- **Roman Sterling:** born and raised in London. Soulful, sensual, sexy voice with a London accent, speaking and singing. Warm and smooth, slightly deep but NOT a baritone and not overly deep. When singing: smooth, soulful mid-range R&B vocal (not baritone), British pronunciation, late-90s UK R&B feel.
- **Kova Bleu:** British accent, speaking and singing. Her surname is always spelled **B-L-E-U** ("Bleu", never "Blue"), pronounced "Blue" (KOH-vah BLOO). Born in London, raised in the US.
- For singing: write lyrics with British words and pronunciation, tell the music model "strong London accent, British pronunciation, not Americanised", generate several versions for the user to pick, and use a lip-sync pass so mouths match the lyrics exactly.

## Characters
- Character sheets live in `characters/` (Roman Sterling, Kova Bleu). Keep each character's face and identity exactly as on their sheet; only change pose, outfit, background, lighting, camera angle or environment.
- Roman Sterling has cropped references in `characters/roman-sterling/` (`ref-face.jpg`, `ref-full-body.jpg`).
- Kova Bleu has cropped references in `characters/kova-bleu/` (`ref-face.jpg`, `ref-full-body.jpg`) for use as image references.
