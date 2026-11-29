# Changelog

All notable changes to Manaforge are documented here.

## [0.9.0] – 2026-11-29
### Added
- Build decks by hand (“✎ Deck selbst bauen” under Deckbau and Decks): choose name, format and source folders, then search your collection by name, type or rules text and add cards and basic lands; you can never add more copies than you own
- Edit mode for every deck now has a card search, basic land buttons and fields for name, format and play style
- Deck colours of hand-built decks follow their cards; hand-built decks can be saved and analysed by the AI

## [0.8.0] – 2026-11-29
### Changed
- AI deck analysis is more consistent and more honest: fixed grading scale (format measured on its own terms, Casual/Limited not against the tournament meta), facts counted by the app (lands, curve, removal, card draw, evasion) instead of AI guesses, lower randomness, and earlier analyses plus applied swaps are passed on so grades don't drift down after following the AI's own advice
- Goal “better than grade 3”: the AI only suggests swaps that clearly improve the deck, states the best grade reachable with your cards and says honestly when nothing better is possible (no swaps instead of downgrades)
- Swap suggestions are double-checked: cards that aren't available are dropped, and swaps the app rates as clearly weaker are marked with a warning
- Colourless cards are explicitly allowed in every deck
### Fixed
- Analysing a deck built from an AI wish (e.g. Star Trek only) could suggest cards from other sets

## [0.7.2] – 2026-11-29
### Fixed
- AI-built decks could have far too few lands (e.g. 11 in a 40-card deck). The app now enforces the usual land count (40 cards: 17, aggro 16; 60 cards: 22–26) by swapping the weakest spells for basic lands, and the AI is told the exact number
- Basic lands are distributed according to the colour symbols of the deck's spells
- Cards outside the deck's colours suggested by the AI are replaced

## [0.7.1] – 2026-11-29
### Fixed
- AI wishes: cards from other sets could end up in the decks (e.g. Avatar cards in a Star Trek request). Sets and folders whose name appears in the wish are now detected by the app itself and take precedence over the AI's interpretation; the AI also sees example cards per set and is told not to include other franchises

## [0.7.0] – 2026-11-29
### Added
- “Wunsch an die KI”: describe in your own words what you want (e.g. “2 decks of 40 cards from my Star Trek cards, easy to play, so I can play against my son”). Gemini works out the number of decks, deck size, matching sets or folders, colours and difficulty, then builds the decks only from those cards
- Decks meant to be played against each other never share physical copies; beginner-friendly decks prefer simple cards and come with tips on how to teach the game
- The interpreted plan is shown above the results (decks, format, sets, “easy”, “no shared copies”, number of matching cards)

## [0.6.1] – 2026-10-26
### Added
- Setting “Verzierung” (decoration strength): subtle (default), medium or strong
### Changed
- Theme decorations are much more subtle by default: edge details, framing pillars, particles and card-art backgrounds are toned down, the background texture is veiled and animations run more calmly, so the cards stay in focus

## [0.6.0] – 2026-10-23
### Changed
- All 16 themes rebuilt on the Mushroom Forest layout: an arch or canopy from both top corners, framing pillars along both screen edges (behind the content), four animated edge details plus two flying companions, and a ground strip with corner groups that keeps the camera button free
- Mono-colour themes follow the basic lands: Cloud Realm (white), Deep Sea cliffs (blue), Dead Swamp (black), Ember Desert (red), Mushroom Forest (green); Arcane Gold becomes a ruined temple at night
- Guild themes: Azorius sky archive with flying books, Dimir sunken ruins with tentacles, Rakdos volcanic cave with chains and a lava lake, Gruul rocks and autumn tree, Selesnya blossoming tree with butterflies, Orzhov gothic cathedral with candles and ghosts, Izzet copper pipes, storm clouds and Tesla coils, Golgari mushroom swamp, Boros sandstone arch with banners, Simic mangroves with cells and corals
- New animated details: blinking crows and frogs, nodding lizards, waving crabs, will-o'-wisps, floating jellyfish and ghosts, dripping stalactites, water ripples, drifting clouds, flying doves and butterflies, a zombie hand
- Theme graphics are now loaded per theme from `themes/<key>.json` (and cached for offline use), which makes `app.js` and `index.html` considerably smaller
- Deck view uses the framing pillars of its colour theme

## [0.5.2] – 2026-10-23
### Changed
- Mushroom Forest theme redesigned from a hand sketch: a tree canopy arching in from both top corners with leaves that sway individually in the wind, tree trunks along both screen edges (behind the content), hanging moss, a curling ivy tendril, glowing bracket fungi with a tiny nodding mushroom character, fairies flying small loops, and a forest floor with roots and mushroom clusters whose caps rock in the wind
- The camera button area stays free of decorations

## [0.5.1] – 2026-10-23
### Added
- Animated edge details in every theme: swaying mushrooms and ferns, a nodding and blinking mushroom character and a head-tilting owl (Mushroom Forest), fluttering fairies, flapping bats, clattering skulls, flickering flames, swimming fish, curling tentacles, spinning gears and runes, waving banners, pulsing cells and more
- Animations pause when background animations are switched off or the system prefers reduced motion
### Changed
- Theme decorations are stored more compactly (base64 instead of URL-encoded SVG)

## [0.5.0] – 2026-10-23
### Changed
- Repository renamed to `manaforge`; the app is now served from the repository root at https://natureneon21-wq.github.io/manaforge/ (existing installations need to be re-added; local data is kept)

### Added
- 16 themes: six mono-colour themes (Arcane Gold, Mushroom Forest, Grave Chant, Dragon Forge, Deep Sea, Cathedral) and one theme per two-colour guild
- Hand-drawn edge decorations per theme that fade towards the centre, plus animated particles (fireflies, leaves, embers, rain, spores, bubbles …)
- Card art backgrounds picked from your own collection (Scryfall art crops, with artist credit)
- Decks open in the theme of their colours, headed by the art of their strongest card
- Settings to toggle animations, card art and deck colour themes

## [0.4.0] – 2026-10-23
### Added
- Selectable price source: Cardmarket, TCGplayer, Cardhoarder or own purchase price (from ManaBox); foil prices, shop links, deck value, weekly price refresh
- Digital folders for MTG Arena, separate from the paper collection; Arena formats Historic, Timeless, Explorer and Alchemy
- Text list import (MTG Arena, Moxfield, Archidekt, MTGO), including Arena-specific set codes
- CSV import into a specific folder
- Option to place close/back controls at the bottom
### Fixed
- Full-screen views (scanner, deck) were cut off at the top on iPhones; safe areas for notch and Dynamic Island
- Collection tiles showed a single “FOIL” badge next to the total count when only some copies were foil
- Language hint when Scryfall has no localised version (e.g. most tokens)
- OCR could not be reloaded after a failed first start without restarting the app

## [0.3.0] – 2026-10-23
### Added
- Built-in card scanner: on-device OCR of collector number, set code, language and name, verified against Scryfall
- Continuous scanning with haptic feedback, undo, “+1”, target folder, foil toggle, set lock and manual search
- Gemini vision fallback for hard-to-read cards

## [0.2.0] – 2026-10-23
### Added
- JSON backup and restore, backup reminder
- Folders (custom and from ManaBox binders), set view, multi-select
- Card detail view with swiping, quantity editing and moving copies between folders
- Card language setting: as scanned / German / English
- Deck building from selected folders

## [0.1.0] – 2026-10-22
### Added
- First prototype: ManaBox CSV import with Scryfall enrichment
- Collection grid with search, colour/type filters and sorting
- Heuristic deck builder for Casual 60, Standard, Pioneer, Modern, Pauper and Limited 40
- Optional Gemini AI deck builder and deck analysis
- Saved decks, editing and export
- Installable PWA with offline support
