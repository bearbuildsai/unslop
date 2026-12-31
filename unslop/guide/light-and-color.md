# Light and color

Fixing something that is already built? Do the light before you change any model. Bad light makes good models look bad.

## What gives it away
- No shadows, so everything looks flat.
- Street lamps glowing at noon.
- Purple and blue on everything.
- Neon on every edge.

## Day
1. Click on Lighting. `GlobalShadows` is on.
2. Too white? Turn `OutdoorAmbient` and `Ambient` down before you touch the sun. When they are too high, the shadow side of things is as bright as the sunny side.
3. Lamps are off. That means the light, and also the glowing part. Neon in the day looks like a white hole. Give the lamp a dull glass color.
4. Pale colors get washed out in the sun. Pick them a bit darker than you want them.

## Night
- Night still has to be playable on a phone, in a bright room. Can you see the ground, the path, and who is coming?
- Make it feel like night with the sky, the moon and a cool color. Not by turning everything black.
- Too dark? Look at `ColorCorrection` first. A high `Contrast` eats everything that is already dark.
- For a scary place, let a few lamps or a torch do the work, and leave dark corners on purpose.

## Inside
- Lamps inside can be on in the day. "Only when it's dark" is for lamps outside.
- Every light comes from something you can see: a lamp, a window, a screen.
- Keep the range inside the room. Without shadows, light goes through walls and floors.
- A few lamps make shadows. The small ones don't need to, and it's faster.
- A room with no lamps that is grey or blue is getting light from somewhere. Check `Ambient` first, then `OutdoorAmbient`, holes, and very thin ceilings.

## Color
- Take the colors from my picture, not from your head.
- If I gave you nothing: two calm colors for most of it, and one accent for the thing that matters. If the accent is everywhere, it's not an accent.
- Bright is fine if my game is bright. Random is not.
- Look at it in the game before you decide. Material and light change the color a lot.

## Glow and effects
- Neon is for thin lines and small lights. Big Neon letters get blurry and hard to read.
- Pick a darker color for Neon than you think. Very bright purple turns pink, and bright yellow turns white.
- Bloom, sun rays and color correction are for the last five percent. Turn them all off for a moment. If it looks bad without them, fix that first.
- There should be one `Atmosphere` and one `Sky` in Lighting, not two.
