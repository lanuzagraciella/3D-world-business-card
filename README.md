# 3D World Business Card — a Claude skill

A reusable [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for
designing and building interactive **3D "tiny world" digital business cards** in Three.js.
Straight on, it reads as a business card; tilted, it is a living miniature world. The name, QR code
and social links are made from the world's own material.

Built from the meadow card at **https://grace-lanuza-business-card.vercel.app**.

## What the skill does
It guides Claude through a five-step workflow, pausing for your approval at each step:

1. **Theme intake.** You share a theme, references and links; Claude proposes 3 concept directions.
2. **Spec, mockups and prototypes.** A written spec plus rough clickable 3D prototypes.
3. **Build layer by layer.** Card, height-map ground, shell fuzz, instanced surface cover, mask-lettering
   identity, landmarks, hero object, creatures, atmosphere and camera, with a screenshot after each layer.
4. **Premium pass.** Shared lighting, cast and contact shadows, translucency, reflections, variation and
   motion polish.
5. **Ship.** Mobile layout, real links, a QR scan test, and deployment to Vercel.

## What's inside
| Path | Contents |
|---|---|
| `SKILL.md` | The workflow, design principles and working rules (what Claude reads first) |
| `references/` | Concept brief, spec template, theme slots (Meadow / Cyberpunk / Underwater / Desert / Winter), build layers, premium + ship checklists, lessons learned |
| `template/` | The complete working engine (Vite + Three.js) to copy and re-theme; start with `template/TEMPLATE.md` |
| `scripts/` | `shot.cjs` (headless screenshots), `qr-check.cjs` (checks the rendered QR scans), `crop.cjs` |

## Requirements
- Node.js 18+ and `npm install` inside `template/` (Vite 5 + Three.js 0.170).
- Optional: Playwright with Chromium, only for `scripts/shot.cjs`; `pngjs` + `jsqr` only for the QR and crop scripts.

## What the scripts do
They're all local: no network calls, no secrets, nothing written outside the folder you choose.
- `scripts/shot.cjs` opens your locally running preview (`localhost`) in headless Chromium and saves PNG screenshots.
- `scripts/qr-check.cjs` reads a local PNG and tries to decode the QR code in it.
- `scripts/crop.cjs` reads a local PNG and writes a cropped copy.

## Install
- **claude.ai:** Settings → Capabilities → Skills → upload a zip of this repo (or the `.skill` file).
- **Claude Code:** copy this folder to `~/.claude/skills/3d-world-card/`, or to
  `.claude/skills/3d-world-card/` inside a project.

Then ask something like: *"Make me a 3D world business card with a cyberpunk theme."*

## Run the template on its own
```bash
cd template
npm install
npm run dev
```
Edit `src/config.js` first (name, links, QR target, layout, colours).

## License
MIT © 2026 Graciella Lanuza. See [LICENSE](LICENSE).
