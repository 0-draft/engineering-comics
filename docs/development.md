# Development

**English** | [日本語](development.ja.md)

Requires Node 24+ and pnpm.

```sh
pnpm install
pnpm dev            # http://localhost:4321/engineering-comics/
pnpm build          # plates, thumbnails, then the static site in dist/
pnpm validate:data  # schema, image sizes, region bounds, license rules
pnpm test           # unit tests (Vitest)
pnpm test:e2e       # Playwright + axe on the built site, desktop and mobile
pnpm lint && pnpm lint:md && pnpm check
```

Every push and pull request runs Biome, markdownlint, `astro check`, Vitest, the data-integrity check, the build, Playwright with axe, an internal link check, actionlint, zizmor and a dependency audit; `main` deploys to GitHub Pages once they pass. CodeQL and a check of every outbound link run weekly. Pull requests also get a Claude review for mistranslations, licensing slips and factual errors, and Dependabot keeps npm packages and Actions current.

## Adding a strip

1. Check the site's license allows adaptation. Only sites marked `"tier": "translated"` in `src/data/sites.json` qualify.
2. Save the original as `public/comics/<slug>.png`, the 2x file when the publisher has one.
3. Draw rough boxes around the lettering and tighten them to the ink with `pnpm measure public/comics/<slug>.png x,y,w,h ...`.
4. Write `src/data/comics/<slug>.json`, run `pnpm plates <slug>`, and look at `public/plates/<slug>.png`.
5. Run the checks. The end-to-end suite fails if any Japanese leaves its box on desktop or mobile.

## How the lettering is made

```mermaid
flowchart LR
  A["Original image<br/>public/comics/"] --> B["plates.ts<br/>erase lettering, keep the drawing"]
  D["Regions<br/>box · English · Japanese"] --> B
  B --> C["Clean plate"]
  C --> E["ComicStage.astro<br/>Japanese set as live text"]
  D --> E
```

1. Each strip in `src/data/comics/<slug>.json` lists its lettering as regions: the box in the image, the original text verbatim, and the Japanese broken into lines by hand.
2. `scripts/plates.ts` erases the lettering from a copy of the art. An ink stroke that lies wholly inside a box is lettering and goes; a stroke that leaves it (a balloon outline, a speech tail, a flowchart diamond) is drawing and stays. Faint anti-aliasing is cleaned up everywhere except right next to a kept stroke.
3. `src/components/ComicStage.astro` sets the Japanese over the plate as real text, positioned in percentages and sized in container-query units, so it scales with the image, stays sharp, and can be searched, selected and read by screen readers.

<img src="./compare-xkcd-1172-workflow.png" alt="xkcd 1172 'Workflow': the original on the left, the Japanese edition on the right" width="100%" />

*“Workflow” by Randall Munroe, [xkcd.com/1172](https://xkcd.com/1172/), CC BY-NC 2.5. Right: Japanese adaptation by wtfe2, same license.*
