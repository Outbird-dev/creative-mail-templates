# Night train departure board

![Night train departure board](preview.png)

From **Nightline**. Subject: "Tonight's departures"

A night train operator's offers on a split-flap departure board.
Every letter on the board is live text, not an image, so it reads with images off and can be filled with real fares.

**Technique:** static

**Size:** HTML 55 KB, images 121 KB

**Files:** `email.html`, `images/` (1 files), `preview.png`

## Client support

- All copy is live text in tables. Built for Gmail, Outlook, Apple Mail and Yahoo.
- The layout still holds when an email app strips the style block.
- Gmail for Android breaks inline gradients, so gradients live in the style block.
- Classic Outlook shows round badges as squares.
- Sent to a real Gmail inbox: every image arrived and SPF, DKIM and DMARC passed. Not yet checked in the Gmail app or Outlook, so test it before you send.

## Photo credits

Photos from Pexels and Pixabay, under their own licenses. They are not covered by the MIT license.

- [Berlin Train Station Platform at Daytime](https://www.pexels.com/photo/berlin-train-station-platform-at-daytime-30310063/) (Pexels)

The brand, people and prices are made up.

## Use it with your AI

Use it with your AI on Mailorama: https://mailorama.dev/e/ob-departure-board
