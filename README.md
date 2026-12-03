# Creative Mail Templates for AI

Fifteen original HTML emails by [Outbird](https://outbird.dev). Each one tries something email is not supposed to do: a window you wipe with your mouse, a telescope you point with a tap, sushi plates that glide past, lighthouse photos that flash their real signals, and portraits drawn only in coloured letters. Every email has a fallback for the clients that can't do the trick, and every one was sent to a real inbox before it went here.

## The emails

| Preview | Name | Technique | Category | Mailorama |
|---|---|---|---|---|
| <a href="wipe-the-window/"><img src="wipe-the-window/preview.png" width="120" alt="Wipe the steamed up window"></a> | [Wipe the steamed up window](wipe-the-window/) | hover | Newsletter | [Open](https://mailorama.dev/e/ob-wipe-the-window) |
| <a href="point-the-telescope/"><img src="point-the-telescope/preview.png" width="120" alt="Point the telescope at tonight's sky"></a> | [Point the telescope at tonight's sky](point-the-telescope/) | click | Promotion | [Open](https://mailorama.dev/e/ob-point-the-telescope) |
| <a href="kaiten/"><img src="kaiten/preview.png" width="120" alt="Sushi plates on a moving belt"></a> | [Sushi plates on a moving belt](kaiten/) | animation | Product launch | [Open](https://mailorama.dev/e/ob-kaiten) |
| <a href="fire-the-next-course/"><img src="fire-the-next-course/preview.png" width="120" alt="A tasting menu served one tap at a time"></a> | [A tasting menu served one tap at a time](fire-the-next-course/) | click | Event invite | [Open](https://mailorama.dev/e/ob-fire-the-next-course) |
| <a href="the-loupe/"><img src="the-loupe/preview.png" width="120" alt="Hover the watch to magnify each part"></a> | [Hover the watch to magnify each part](the-loupe/) | hover | Promotion | [Open](https://mailorama.dev/e/ob-the-loupe) |
| <a href="light-list/"><img src="light-list/preview.png" width="120" alt="Six lighthouses flashing their names"></a> | [Six lighthouses flashing their names](light-list/) | gif | Newsletter | [Open](https://mailorama.dev/e/ob-light-list) |
| <a href="departure-board/"><img src="departure-board/preview.png" width="120" alt="Night train departure board"></a> | [Night train departure board](departure-board/) | static | Promotion | [Open](https://mailorama.dev/e/ob-departure-board) |
| <a href="nani/"><img src="nani/preview.png" width="120" alt="A grandmother drawn in her recipe"></a> | [A grandmother drawn in her recipe](nani/) | letters | Newsletter | [Open](https://mailorama.dev/e/ob-nani) |
| <a href="rabbit-hole/"><img src="rabbit-hole/preview.png" width="120" alt="Alice drawn in the letters of Chapter One"></a> | [Alice drawn in the letters of Chapter One](rabbit-hole/) | letters | Product launch | [Open](https://mailorama.dev/e/ob-rabbit-hole) |
| <a href="biscuit/"><img src="biscuit/preview.png" width="120" alt="A rescue dog drawn in her own profile"></a> | [A rescue dog drawn in her own profile](biscuit/) | letters | Event invite | [Open](https://mailorama.dev/e/ob-biscuit) |
| <a href="going-down/"><img src="going-down/preview.png" width="120" alt="A sale that grows floor by floor"></a> | [A sale that grows floor by floor](going-down/) | static | Promotion | [Open](https://mailorama.dev/e/ob-going-down) |
| <a href="contact-sheet/"><img src="contact-sheet/preview.png" width="120" alt="Your film roll as a contact sheet"></a> | [Your film roll as a contact sheet](contact-sheet/) | static | Notification | [Open](https://mailorama.dev/e/ob-contact-sheet) |
| <a href="specimen-cabinet/"><img src="specimen-cabinet/preview.png" width="120" alt="A cabinet of shells, catalogued"></a> | [A cabinet of shells, catalogued](specimen-cabinet/) | static | Product launch | [Open](https://mailorama.dev/e/ob-specimen-cabinet) |
| <a href="kintsugi/"><img src="kintsugi/preview.png" width="120" alt="What we broke this year, repaired in gold"></a> | [What we broke this year, repaired in gold](kintsugi/) | static | Newsletter | [Open](https://mailorama.dev/e/ob-kintsugi) |
| <a href="cyanotype/"><img src="cyanotype/preview.png" width="120" alt="A sun print kit, step by step"></a> | [A sun print kit, step by step](cyanotype/) | static | Product launch | [Open](https://mailorama.dev/e/ob-cyanotype) |

Techniques:
- **static**: layout and live text only, nothing moves.
- **hover**: changes under the mouse.
- **click**: tap to change what you see, with CSS only.
- **animation**: CSS motion.
- **gif**: animated GIFs where the motion is the message.
- **letters**: portraits drawn in coloured live text, no images.

## Use them with your AI

Every email here is also on [Mailorama](https://mailorama.dev), the email writing knowledge base for AI. It has 200+ real emails, each with design JSON you can feed to a model.

- Agent Skills: a SKILL.md your agent can load to write emails in a given style.
- MCP server: https://mailorama.dev/mcp. It needs a free account and an API key from https://mailorama.dev/settings/api-keys.
- Setup for your AI tool: https://mailorama.dev/ai

Each email folder links to its own Mailorama page.

## How to use an email

1. Open `email.html` in a browser to see it work. Hover and click emails need a computer browser.
2. Swap the copy and the images. Keep the image paths relative to `images/`, or upload the images and use full URLs before you send.
3. If there is an `email.mjml`, you can edit that and rebuild the HTML with [MJML](https://mjml.io).
4. Test in [Litmus](https://www.litmus.com) or [Email on Acid](https://www.emailonacid.com) before you send. Each folder's README lists what each client shows.

## License

The HTML and MJML code is under the [MIT license](LICENSE), copyright 2026 Outbird.

The photos are from Pexels and Pixabay under their own licenses ([Pexels license](https://www.pexels.com/license/), [Pixabay license](https://pixabay.com/service/license-summary/)). They are not covered by the MIT license. Don't resell them unaltered.

## Credits

Photo credits are listed per email in each folder's README and all together in [CREDITS.md](CREDITS.md). All brands, people and prices in the emails are made up.
