# Saucer Derby

An alien demolition derby that runs in your browser. Eight flying saucers, one arena, a few cows and, eventually, a black hole. Last one flying wins.

[![Saucer Derby](docs/preview.jpg)](docs/promo.mp4)

[Watch the promo](docs/promo.mp4)

## Run it

The whole game is one file, `index.html`, with no build step. Serve the folder and open it:

```bash
python3 -m http.server 8000
```

Then go to <http://localhost:8000>. You need a browser with WebGL2, and an internet connection for three.js and the fonts.

## Controls

| | Keyboard | Xbox controller |
|---|---|---|
| Drive and steer | WASD or arrow keys | RT and left stick |
| Boost | Shift | A |
| Slam | Space | B |
| Tractor beam: hold to grab, let go to throw | E | X |
| Director camera | C | View |
| Hide the HUD | H | D-pad down |
| Sound | M | D-pad up |

If it runs slowly, pause and lower the Graphics setting.

## How it works

- **Rendering:** [three.js](https://threejs.org) with custom shaders, an HDR post-processing chain, floor reflections, and a half-resolution layer for fire and smoke. Resolution adjusts itself to hold the frame rate.
- **Physics:** hand-written, stepped 120 times a second. Impacts dent the hull meshes, and wrecks split into pieces cut from the damaged ship.
- **Sound:** synthesized live with Web Audio, with no audio files.

Built with [Claude Code](https://claude.com/claude-code).
