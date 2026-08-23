# Jaykumar Pardeshi — The Iron Throne

A dark, cinematic, Westeros-inspired developer portfolio for GitHub Pages.

### Included
- Original medieval/dark-fantasy visual system
- House-inspired heraldic cards
- Animated watcher/eye centerpiece
- GSAP entrance and scroll choreography
- Cursor glow, magnetic buttons and parallax
- Responsive mobile/tablet/desktop layout
- Selected short Game of Thrones quotes
- Original developer-themed lines inspired by the tone of the show
- `resume.pdf` included

### GitHub Pages
Upload `index.html` and `resume.pdf` to the repository root, then enable:
**Settings → Pages → Deploy from a branch → main → /root**

The page uses CDN-hosted GSAP, Lucide icons and Google Fonts, so an internet connection is required for those enhancements.

The design uses original CSS artwork rather than copied TV stills, character renders, logos, or fan-art assets.


## Visuals
`westeros-hero.png` is an original generated fantasy artwork created for this portfolio. It is used as the cinematic hero background; no HBO screenshot or character still is bundled.


## Scroll Intro
The landing page now uses a long, scroll-driven mechanical-map sequence: an astrolabe/sun, rotating mechanisms, a fantasy realm map, cities that rise from the map, flowing red liquid, credits, and a final developer title reveal. It is an original implementation inspired by the visual grammar of prestige fantasy title sequences, not a reproduction of HBO's actual opening animation or music.


### Interaction model
The intro is intentionally scroll-driven: the viewport is a sticky camera, while each full-screen scroll panel activates the next realm. The red route is an SVG "blood river" that progressively reveals from the Wall through Winterfell, the Citadel, Dragonstone, the Iron Stack, and finally the title reveal. `scroll-snap-type` keeps the transitions feeling like deliberate title-sequence cuts rather than a conventional webpage.


## Cinematic Realm V2
The intro is a scroll-controlled, original fantasy-map homage: astrolabe/sun, concave map, clockwork gears, structures rising from the map, a single continuous blood route, a moving blood bead, camera zoom/tilt transitions, and information-rich realm cards. Desktop wheel, keyboard and touch each advance one realm at a time. The eight realms cover education, Java/Spring backend, broader skills, projects, achievements and contact. No HBO footage, title animation or original theme music is bundled.
