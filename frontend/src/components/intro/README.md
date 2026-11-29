# Intro animation (Mist Breathing)

A one-time, full-screen intro. It is decorative and independent of the air-quality logic.

| File | Role |
|---|---|
| `MistIntro.tsx` | Runs the sequence on an animation-frame loop and calls `onReveal` (show the dashboard) and `onComplete` (remove the intro) |
| `intro-timeline.ts` | The choreography: when each stage starts and how smog, cracks, heat and loading progress change over time (tested in `intro-timeline.test.ts`) |
| `scene.ts` | Shared layout of the strike scene: impact point, horizon and crack texture size |
| `Katana.tsx` | The katana, drawn as SVG |
| `lightning.ts` | Procedural lightning bolts, drawn on a 2D canvas |
| `impact-fx.ts` | Particles when the lightning hits: sparks, rock debris, dust and embers |
| `../smog/` | The WebGL smog layer (`SmogCanvas.tsx`, `smog-shader.ts`), which keeps drifting behind the dashboard afterwards |
| `../ground/` | The WebGL ground plane and its crack texture (`GroundCanvas.tsx`, `ground-shader.ts`, `crack-texture.ts`) |

Visitors whose system asks for reduced motion skip the intro entirely (`src/lib/reduced-motion.ts`).
