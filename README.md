# Awesome Browser Games & HTML5 Resources

A curated directory of browser games, HTML5 game projects, web game engines, development tools, and learning resources.

The web is a place to play games, experiment with interactive ideas, and build games that run across devices. This list brings together useful places to discover browser games and practical resources for people who create them.

Whether you're looking for something to play or choosing a technology for your next web game project, this directory is a starting point.

## Contents

- [Discover Browser Games](#discover-browser-games)
- [HTML5 Game Platforms](#html5-game-platforms)
- [Open-Source Game Projects and Examples](#open-source-game-projects-and-examples)
- [Game Engines and Frameworks](#game-engines-and-frameworks)
- [Graphics and Browser Technologies](#graphics-and-browser-technologies)
- [Learning and Game Design Resources](#learning-and-game-design-resources)
- [Performance and Compatibility](#performance-and-compatibility)
- [Publishing a Browser Game](#publishing-a-browser-game)
- [Choosing the Right Starting Point](#choosing-the-right-starting-point)
- [Contributing](#contributing)
- [Related Resource](#related-resource)

## Discover Browser Games

Places to find games that can be played directly in a web browser.

- [PlayFiddleBops](https://www.playfiddlebops.com/) — A browser-based game destination for people who want to discover and play web games.
- [itch.io — HTML5 Games](https://itch.io/games/html5/platform-web) — A large collection of independent games that can be played in a browser. Check each game's page for its price, requirements, and usage terms.
- [itch.io — Top-Rated HTML5 Games](https://itch.io/games/top-rated/html5) — A discovery page for highly rated browser-playable HTML5 games.
- [Rungaroo](https://www.rungaroo.com/?utm_source=tomsjson50_awesome_browser_games_resources&utm_medium=directory&utm_campaign=rg_b3_1229&utm_content=submission) — A free daily word ladder played in the browser: change one letter at a time to get from the start word to the target, and every step must be a real word.

**What to check before adding a game**

- Does the game load and work in a current desktop browser?
- Is it playable on mobile, or does it require a keyboard?
- Is the game free, paid, or supported by ads?
- Does the developer provide an official page?
- Is the game still available and maintained?

A game being playable in a browser does not mean its source code or assets are open source.

## HTML5 Game Platforms

Platforms and directories that help developers publish or discover browser games.

- [itch.io](https://itch.io/) — An independent game publishing platform with support for browser-playable HTML5 games.
- [GitHub](https://github.com/) — Useful for hosting open-source game projects, source code, prototypes, and development examples.

When linking to a game hosted on a third-party platform, prefer its official project page rather than copying game files or embedding the game without permission.

## Open-Source Game Projects and Examples

Repositories and example collections that make it easier to learn from real browser-game code.

- [Phaser Examples](https://github.com/phaserjs/examples) — Official examples for the Phaser HTML5 game framework. Useful for exploring implementation patterns and individual game features.
- [Phaser](https://github.com/phaserjs/phaser) — The open-source framework repository. Review its license and project documentation before using it in your own work.

**How to evaluate an open-source game project**

- Read the repository license before reusing code.
- Check whether art, music, fonts, and sound effects have separate licenses.
- Look at the latest commits and open issues to understand the project's current condition.
- Follow the original author's attribution requirements.
- Do not assume that a public GitHub repository grants permission to reuse every included asset.

## Game Engines and Frameworks

Frameworks and engines for building interactive games that run on the web.

- [Phaser](https://phaser.io/) — A JavaScript and TypeScript framework focused on 2D HTML5 games, with Canvas and WebGL rendering.
- [PixiJS](https://pixijs.com/) — A 2D rendering library for creating interactive graphics and experiences in the browser.
- [Godot Engine](https://godotengine.org/) — An open-source game engine that can export projects to the web. Review its web export requirements and feature limitations before choosing it for a project.
- [Three.js](https://threejs.org/) — A JavaScript library for creating 3D graphics in the browser.

The best choice depends on the project. A lightweight interactive game may not need a full engine, while a larger project can benefit from built-in scene management, asset loading, input handling, and physics systems.

## Graphics and Browser Technologies

Core browser technologies used to render and run web games.

- [MDN — Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) — Documentation for drawing 2D graphics with JavaScript and the HTML canvas element.
- [MDN — WebGL API](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) — An introduction and reference for hardware-accelerated graphics in the browser.
- [MDN — Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) — Documentation for controlling audio and building sound experiences on the web.
- [MDN — Pointer Events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) — A unified approach to handling mouse, pen, and touch input.
- [MDN — Game development](https://developer.mozilla.org/en-US/docs/Games) — Web development resources and guides related to browser games.

These technologies solve different problems. Canvas is commonly used for 2D drawing, WebGL for GPU-accelerated graphics, and Web Audio for sound processing. A project may use them directly or through a game framework.

## Learning and Game Design Resources

References for learning game development and improving the player experience.

- [Phaser Documentation](https://phaser.io/learn) — Guides and learning material for building games with Phaser.
- [MDN Web Docs](https://developer.mozilla.org/) — Reference material for the browser APIs and web technologies used in game development.
- [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/) — Practical considerations for making games more accessible to a wider range of players.
- [The HTML Living Standard](https://html.spec.whatwg.org/) — The web platform specification for HTML.

Useful topics to explore include:

- Game loops, input handling, and state management
- Collision detection and simple physics
- Level design, difficulty curves, and player feedback
- Keyboard, mouse, touch, and controller support
- Readable interfaces and accessible controls
- Audio feedback and animation timing

## Performance and Compatibility

A browser game should be tested on more than the developer's own machine.

Consider these areas during development:

- **Rendering:** Avoid unnecessary redraws and use an appropriate rendering approach for the game.
- **Asset loading:** Compress images and audio, and avoid loading large assets before they are needed.
- **Frame timing:** Use browser animation scheduling rather than assuming a fixed frame rate.
- **Input:** Test keyboard, mouse, and touch interactions where relevant.
- **Responsive layout:** Make sure the game fits different viewport sizes without hiding important controls.
- **Device support:** Test on lower-powered devices as well as desktop hardware.
- **Accessibility:** Provide clear instructions and alternatives where practical.

Useful references:

- [MDN — Performance](https://developer.mozilla.org/en-US/docs/Web/Performance)
- [Chrome for Developers — Web Vitals](https://web.dev/articles/vitals)

Performance depends on the game, browser, device, and implementation. Avoid relying on a single benchmark as proof that a game will run well everywhere.

## Publishing a Browser Game

Before releasing a game, check the following:

1. **Choose a hosting destination.** Make sure the platform supports the files and runtime requirements of your game.
2. **Test the production build.** Check loading, audio, input, and navigation after deployment.
3. **Document controls.** Explain how to start, pause, and play the game.
4. **Check mobile behavior.** Confirm whether touch controls and smaller screens are supported.
5. **Review licenses.** Verify the permissions for code, images, music, fonts, and other assets.
6. **Provide a project page.** Include a description, screenshots, credits, and a way to contact the developer.

For Godot projects, consult the official [web export documentation](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html) before selecting a hosting setup.

## Choosing the Right Starting Point

| Your goal | A reasonable starting point |
|---|---|
| Find browser-playable games | itch.io HTML5 Games |
| Build a 2D browser game | Phaser |
| Render interactive 2D graphics | PixiJS |
| Build a 3D browser experience | Three.js or WebGL |
| Use a general-purpose game engine | Godot |
| Learn browser graphics fundamentals | MDN Canvas and WebGL guides |
| Study framework examples | Phaser Examples |

These are starting points, not universal recommendations. Compare project requirements, learning curve, platform support, licensing, and long-term maintenance before committing to a technology.

## Contributing

Suggestions are welcome. If you know a useful browser game, open-source project, development tool, or learning resource that belongs here, please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting it.

The goal is to keep this directory useful, accurate, and easy to navigate—not to collect every link on the web.

## Related Resource

Looking for more browser games to play? Visit [PlayFiddleBops](https://www.playfiddlebops.com/).

---

## Disclaimer

This is an independent, community-oriented resource list. It is not affiliated with or endorsed by the developers, platforms, frameworks, or projects listed above.

Third-party names and links belong to their respective owners. Their inclusion does not imply endorsement. Please review each project's current documentation, license, and terms before using it.

If you find a broken link or outdated entry, contributions and corrections are appreciated.
