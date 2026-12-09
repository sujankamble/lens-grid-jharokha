# Lens Grid Studio · Jharokha (version 2)

Live: https://sujankamble.github.io/lens-grid-jharokha/

A real-time three.js walk through a golden-hour Indian palace, in five scroll chapters:

1. **Jharokha courtyard:** carved overhanging balconies with jali screens above a jade pool, shown as an illustration projected onto the 3D scene from the camera's own viewpoint (the cursor still moves the sun across it)
2. **Reflecting channel:** a Mughal arcade of cusped arches whose channel runs on, past a carved balustrade and tiled floors, into the baori
3. **Baori:** a stepwell interior of arched galleries around still water, an illustrated two-layer parallax backdrop framed by a sandstone parapet
4. **Stepwell descent:** zig-zag flights carved with a continuous frieze of cusped niches, enclosed by 3D galleries and a ceiling with a circular skylight that mirror in the pool
5. **Diyas at dusk:** floating lamps on the stepwell water, each with its own ripple rings and warm glow

**Illustrated look:** thin terracotta linework is drawn on every real edge from the scene's depth, so the architecture reads as one hand-drawn set.

**Cursor effects:** the cursor moves the sun (jali shadows slide), carries a diya flame, scatters marigold petals that ripple the water, and stirs a GPU fluid simulation. A lens pass adds barrel distortion, colour split, vignette and grain.

**Work page (`work.html`):** a filmic three.js project grid with fold-back cards, fluid push and hover focus.

**Controls:** scroll or arrow keys to move, the dots on the right jump between chapters, press **L** to toggle the lens, the globe button opens effect settings.

Each page is a single HTML file loading three.js, lil-gui and fonts from public CDNs; the illustrated artwork lives in `assets/`.

Other versions: [3D room (v1)](https://sujankamble.github.io/lens-grid-demo/) · [Pichwai jharokhas (v3)](https://sujankamble.github.io/lens-grid-pichwai/)
