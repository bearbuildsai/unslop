# Menus, shops, HUD

## What gives it away
- An emoji on everything.
- Every card has its own color, and every button is shouting.
- A dark box with round corners, a thin border, and text in the middle.
- Purple to blue gradients. Glow around everything.
- Three buttons that all look like the main one.

## Before you build
1. Say what a player opens this for. One sentence. That thing is the biggest.
2. Ask where this menu lives in my world. A robot game can have a shop on an old computer. That idea is worth more than any style. If you don't have one, ask me.
3. If I sent a screenshot from another game, learn why it's clear. Don't copy it. Put both next to each other as grey boxes. If the boxes are the same, start again.
4. For something big, show me a picture of it before you write any code.

## Layout
- One grid. Every card has the same size and the same parts in the same place: picture, name, price, button.
- Three rows of text on a card, at most. If it doesn't fit, take a row out. Don't make the text smaller.
- One main button on each card, always in the same spot.
- The picture fills most of its space. Leave a clear gap between cards.
- Put the thing players want most at the top, not in a corner.

## Color has a job
One color, one meaning, in the whole game. This is what I use:

| Color | It means | It also says |
|---|---|---|
| Green | You can buy it | The price |
| Orange | You don't have enough | How much more you need |
| Grey | It's locked | What you have to do to open it |

Already bought looks different from locked. Don't use only color, because some players can't see the difference.

## Text and icons
- One font family. Two sizes do most of the work.
- Real icons, all in one style. No emojis, and no locks built out of little frames.
- Numbers are the easiest thing to read on the card. Put them on a calm background, never on top of busy art.
- Plain words. "Buy", not "Acquire".

## On the screen while you play
- Keep the middle free. Small things go at the edge.
- "+5" is a small line, not a banner.
- Cards don't pulse, grow or bounce to get attention. If something has to move, move the picture inside the card.

## Phones
- Use Scale for size and position, not Offset. Add `UIAspectRatioConstraint` so things keep their shape.
- Look at it on a small phone, a tablet and a computer. Studio has a device list for this.
- A menu takes about the same part of the screen on a phone as on a computer. Don't blow it up. If a button is hard to hit, make the invisible area around it bigger.
- Stay away from the thumbstick, the jump button and the top bar.

## Try the ugly cases
Zero money. A price with nine numbers. A very long name. Nothing in the list. Everything bought. A controller.

## Roblox things that go wrong
- `TextScaled` stops growing at 100 pixels.
- `ClipsDescendants` can miss things when something is rotated or has round corners. If you see parts sticking out, use a `CanvasGroup`.
- A `UIStroke` with a fixed thickness looks thick on a phone and thin on a big screen. Set `StrokeSizingMode` to `ScaledSize`.
- Use `Activated` for buttons. It works with touch, mouse and controller.
