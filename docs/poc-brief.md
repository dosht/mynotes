# mynotes POC brief

## Goal

Write with Apple Pencil on an iPad, in a web page, and have it feel good enough to keep building on.

## Behaviour

- One full-screen canvas.
- The pencil draws, with pressure and tilt affecting the stroke.
- A resting palm draws nothing.
- The page does not scroll, zoom or select while writing.

## Constraints

- Plain JavaScript, HTML canvas and Pointer Events. No framework.
- Runs in Safari on iPad.

## Order, riskiest first

1. Pencil input on a real iPad: lag, pressure, tilt, palm rejection.
2. Stroke quality: smooth lines in fast handwriting, sharp on a high-density screen.

## Not in the POC

Saving, accounts, sync, multiple pages, handwriting recognition. The direction after the POC is still open.
