# File upload remix

A file upload card that feels physical. Hold a file over it and the surface sinks under your cursor. Let go and a ripple spreads from the spot where it landed.

Uploads are simulated. No files leave your browser.

## Pages

- `index.html`: the original dark card
- `remix.html`: the same card with a control panel and eight themes, including Christmas, Nepal and Tihar night

## Run it

Open either file in a browser. There is nothing to install or build. Fonts load from Google Fonts.

## How it works

- The card is a small height field drawn on a canvas. It is pressed down under the cursor and held flat at the edges.
- Light and shadow come from the slope of that surface, drawn as dots with an 8x8 Bayer dither.
- A drop adds a ripple that fades as it spreads.
- One animation loop runs the press, ripple, drag and progress bars, and stops when nothing is moving.
- Motion is reduced when the system asks for it.

## Next idea

Give files weight: a small image would barely press the card, and a large video would sink deeper and send out a bigger ripple.

## Credit

The interaction is recreated from a video of someone else's concept. Built with Claude Code.
