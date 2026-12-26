<h1 align="center">Fly With Me</h1>

<p align="center">
  <img
    alt="A yellow paraglider above wooded coastal hills at sunrise"
    src="assets/hero.png"
    width="960"
  />
</p>

Fly With Me is a quiet, browser-based paragliding experience. Drift from sunlit valleys to cloud tops and starry skies in an endless procedural world. Let the paraglider fly itself, or take over whenever you like.

[Run it locally](CONTRIBUTING.md#running-the-source), then press **Begin**. [View the project on GitHub.](https://github.com/Tmm0k/fly-with-me)

## Controls

| Input | Action |
| --- | --- |
| Left-drag | Orbit the paraglider and keep the view where you leave it. |
| Right-drag or touch-drag | Steer left or right, climb or descend. |
| Mouse wheel | Zoom in or out. |
| Arrow keys | Briefly nudge heading or altitude. |
| **Pause** or Space with the flight view focused | Pause or resume flight and sound. Reduced-motion settings start the flight paused. |
| **Sound** and volume slider | Mute or adjust the browser-generated audio. |
| **Appearance** | Customize the canopy and pilot colors. Changes are visible immediately. |

The page remembers your flight, camera, appearance, and sound settings. **Share this world** links to the current seed so others can open the same world. Set `?seed=<number>` to choose a world. If the seed matches your saved flight, **Begin** resumes it.

WebGPU is used when available over HTTPS or localhost. Add `?webgl=1` to force WebGL2.

[Project vision](VISION.md) · [Contributing](CONTRIBUTING.md) · [Engine guidelines](AGENTS.md) · [MIT license](LICENSE)
