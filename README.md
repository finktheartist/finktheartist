# Justin Finkelman

I build interface parts you want to touch, and agent systems that can be left alone with real work.

By day I am a Senior AI Engineer at [Addition](https://addition.ml), building demos and prototypes that explain agentic AI to people who have not met it yet. Before that: illustration, game art, and ten years running a screen printing studio, which is where I learned that nothing is finished until somebody else can use it on a deadline.

[Portfolio](https://finktheartist.tech) · [UI library](https://ui-sets.vercel.app) · [Substack](https://finktheartist.substack.com) · [LinkedIn](https://www.linkedin.com/in/justin-finkelman/) · [Email](mailto:finktheartist@gmail.com)

---

## Ordinary controls that overreact

<a href="https://sakuga-vfx.vercel.app"><img src="assets/sakuga-button.gif" width="640" alt="Sakuga VFX: a Confirm button is pressed, squashes flat, and throws an impact burst, smoke, crystal chips and the brushed lettering ドン! before settling with a check mark"></a>

That is a Confirm button. Press it and it squashes flat, inverts for one frame, a burst goes off behind it, clouds roll off the corners, and ドン! lands above it in brushed ink. Then it puts a check mark on itself and goes back to being a button. It still submits the form.

**[Sakuga VFX](https://github.com/finktheartist/sakuga-vfx)** is ordinary UI controls that react the way a key animator would sell a hit. Plain at rest. Every effect is drawn in code on one canvas, with 38 manga sound-effect words that were painted and then traced to vector paths. The toggle is 43 painted frames, and [the first try](https://github.com/finktheartist/sakuga-vfx/tree/main/making-of) is still in the repo. It started in November as twelve controls. It is thirty-one now.

```sh
npx shadcn add finktheartist/sakuga-vfx/button
```

I keep doing this. There are twelve sets so far, and each one asks the same question about a different material: what if the slider were a trombone, or two energy beams, or a rake in a tray of sand.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://rubber-hose-ui.vercel.app"><img src="assets/rubber-hose-button.gif" alt="Rubber Hose UI: a grinning red dome button gets bopped and comes back black-eyed and bandaged, with birds circling his head"></a>
<br><br>
<b><a href="https://github.com/finktheartist/rubber-hose-ui">Rubber Hose UI</a></b>
<br>
A 1930s cartoon in which every control is a character. The button is a red dome who gets bopped. The slider is a trombone. The toast notification is a toaster. Eleven of them.
</td>
<td width="33%" valign="top">
<a href="https://aura-clash-ui.vercel.app"><img src="assets/aura-clash-hold.gif" alt="Aura Clash UI: a hold-to-delete button draws a rune seal, implodes and detonates"></a>
<br><br>
<b><a href="https://github.com/finktheartist/aura-clash-ui">Aura Clash UI</a></b>
<br>
Twelve controls that borrow their timing from anime fighting games. The slider is two beams pushing against each other. Hold to confirm draws a rune seal and leaves a crater.
</td>
<td width="33%" valign="top">
<a href="https://finktheartist.github.io/capsule-club-ui/"><img src="assets/capsule-club.png" alt="Capsule Club UI: a gacha machine that takes a star rating, next to a toggle switch made of a capsule"></a>
<br><br>
<b><a href="https://github.com/finktheartist/capsule-club-ui">Capsule Club UI</a></b>
<br>
Six cel-shaded 3D gacha machines doing office work. The dropdown is a claw machine. The star rating dispenses one of 50 holographic stickers, which nobody asked for.
</td>
</tr>
</table>

The rest, in no order I can defend:

- **[Pixel Worlds](https://github.com/finktheartist/pixel-worlds)**. A living pixel-art scene inside each control. The delete button has a dragon asleep in it. Hold the button and the fire is the fill.
- **[Cockpit UI](https://github.com/finktheartist/cockpit-ui)**. The cockpit of a 1990s giant-robot anime. You hold the confirm button until the robot launches.
- **[Soap Film UI](https://github.com/finktheartist/soap-film-ui)**. Real thin-film interference over a small fluid simulation that your hand stirs. Holding the button blows a bubble until it bursts.
- **[Pinball UI](https://github.com/finktheartist/pinball-ui)**. Photographed pinball parts. Delete is the drain, and SHOOT AGAIN is undo.
- **[Hangtag UI](https://github.com/finktheartist/hangtag-ui)**. Streetwear hardware. The switch is a quick-release buckle and the toast arrives sealed in a polybag.
- **[Paradise OS UI](https://github.com/finktheartist/paradise-os-ui)**. Parts from a 1995 that never quite happened. The music player is a CD you turn to change the song.
- **[Zen Sand UI](https://github.com/finktheartist/zen-sand-ui)**. Simulated sand. The slider is a rake.
- **[Fruit Studio UI](https://github.com/finktheartist/fruit-studio-ui)**. Macro-photographed fruit on porcelain. The confirm button is a fig you hold until it bursts.

More than a hundred controls in all, and [one page that plays most of them](https://ui-sets.vercel.app). A control is a single file that defines a custom element, with its drawings and sounds inside it, so there is nothing else to fetch and no build step. Under each drawing is a real control: keyboard, screen reader, form.

They are built for agents as much as for people. Every control in the library has a button that copies a prompt for your coding agent, and Pixel Worlds ships the skill its six were made with, so your agent can make a seventh. It will get a reasonable first pass. Mine took many rounds of looking at frames and fixing them, and yours will too.

## How they get made

I run four agents across three machines: Claude Code, Codex, Gemini, and Hermes, an agent I built that lives on a rented server and talks to me over Telegram. They share a job ledger and a memory. Since July the ledger has taken close to three thousand jobs, and all twelve sets above came out of it.

Making the agents smarter was never the hard part. These are the rules that were.

- **Permission lives below the model.** Every job carries named capabilities: read, write, network, send, deploy, publish, spend, destructive. An agent checks the ledger before a sensitive action, and a denial means stop and ask me. The model does not get a vote on its own permissions.
- **A yes is for exact bytes.** Anything that reaches a person or a public page is approved as a sha256 of the final file, and the approval works once. Change a comma after I say yes and the yes is gone. This README was published that way.
- **One memory, and I am the editor.** What one agent learns goes into a shared store as a candidate. The others only get it after I decide it is worth keeping.
- **One message a day.** The whole fleet gets a single digest at eight in the morning, and every line in it is a decision I can make from my phone. When nothing needs me, the script prints `[SILENT]` and no message is sent. That string is my favorite feature.

The system itself is private, and its safety rules have their own test suite.

## Write-ups

Most of the agent work lives in private repos, so these link to case studies instead of code.

- **[Glyph Agent](https://finktheartist.tech/glyph-personal-agent)**. Where the fleet started: a persistent agent on a server with cross-session memory, scheduled briefings, and Telegram as its only interface.
- **[From Sketch to 3D](https://finktheartist.tech/sketchbook-ml-to-3d)**. Sketchbook drawings become rigged, walking 3D characters in a browser. A model judges each stage against a written rubric and refuses to spend money when it predicts a defect.
- **[Monodoro](https://finktheartist.tech/monodoro)**. A focus timer with a habit loop. My first iOS app.

I also write about how these get built, including the parts that went badly. Start with [I asked a model to find a dog. It gave me six chairs.](https://finktheartist.substack.com/p/i-asked-a-model-to-find-a-dog-it)

## Also on the shelf

[Swatch Rack](https://github.com/finktheartist/swatch-rack) is a rack of paper color cards that suggests palettes from cards that exist. [Book Shelf](https://github.com/finktheartist/book-shelf) is a bookcase where every binding is generated from the title and author alone. [Bubble Wrap Simulator](https://github.com/finktheartist/bubble-wrap-simulator) is a room with more than 43,000 bubbles and a bowling cannon.

---

Chicago area. If something here is broken, open an issue on that repo. I would like to know.
