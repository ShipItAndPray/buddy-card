# BuddyCard

Generate shareable trading cards for your Claude Code `/buddy`. Enter your username, get a beautiful collectible card with your buddy's species, rarity, stats, and shiny status.

**[Live Demo](https://shipitandpray.github.io/buddy-card/)**

## Features

- 18 unique buddy species with ASCII art sprites
- 5 rarity tiers: Common, Uncommon, Rare, Epic, Legendary
- 5 stat bars: Debugging, Patience, Chaos, Wisdom, Snark
- 1% chance shiny variant with gold border animation
- Deterministic — same username always gives the same buddy (Mulberry32 PRNG)
- Download as PNG or copy share link
- Mobile responsive dark theme
- No dependencies, no build step — single HTML file

## How It Works

Your username is hashed and fed into a [Mulberry32 PRNG](https://gist.github.com/tommyettinger/46a874533244883189143505d203312c) to deterministically generate your buddy's species, rarity, stats, and shiny status. The same input always produces the same card.

## Species

duck, goose, blob, cat, dragon, octopus, owl, penguin, turtle, snail, ghost, axolotl, capybara, cactus, robot, rabbit, mushroom, chonk

## Tech

- Pure HTML/CSS/JS — no framework, no build step
- HTML5 Canvas for card rendering
- `canvas.toBlob()` for PNG export
- Deterministic Mulberry32 PRNG

## License

MIT
