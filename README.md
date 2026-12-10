# Lens Grid Studio · Jharokha (version 2)

Live: https://sujankamble.github.io/lens-grid-jharokha/

A real-time three.js walk through a golden-hour Indian palace, in five scroll chapters:

1. **Jharokha courtyard:** carved overhanging balconies with jali screens above a jade pool, shown as an illustration projected onto the 3D scene from the camera's own viewpoint (the cursor still moves the sun across it)
2. **Reflecting channel:** a Mughal arcade of cusped arches whose channel runs through a tall scalloped entrance arch into the baori
3. **Baori:** one continuous 3D water court: arcades with stepped arch orders, aligned piers with plinths and capitals, bracketed cornices, carved spandrels and low jali; a square roof bay receding through a faceted octagon to a moulded circular oculus with birds overhead; a layered multifoil arch in the foreground; a recessed pool with coping, flanking stairs and a raised rear gallery with paired stairs, all paved in rose sandstone. The reveal camera (wide lens, eye height and gaze solved against the reference painting) reproduces its composition
4. **Stepwell descent:** down the same shaft to the pool seen at the reveal, with the galleries mirrored in the water
5. **Diyas at dusk:** solid terracotta lamps with oil, cotton wicks and flames on the wick tips drift on a calm pool. About a dozen wait unlit: bring the cursor's flame to one, tap it on touch, or use the **Light a diya** button (keyboard). The wick catches, warmth spreads to the clay and oil, and one small ripple crosses the reflections.

**Cursor effects:** the cursor moves the sun (jali shadows slide), carries a diya flame, scatters marigold petals that ripple the water, and stirs a GPU fluid simulation. A lens pass adds barrel distortion, colour split, vignette and grain.

**Work page (`work.html`):** a filmic three.js project grid with fold-back cards, fluid push and hover focus.

**Controls:** scroll or arrow keys to move, the dots on the right jump between chapters, press **L** to toggle the lens, the globe button opens effect settings.

Each page is a single HTML file loading three.js, lil-gui and fonts from public CDNs; the illustrated artwork lives in `assets/`.

Other versions: [3D room (v1)](https://sujankamble.github.io/lens-grid-demo/) · [Pichwai jharokhas (v3)](https://sujankamble.github.io/lens-grid-pichwai/)
