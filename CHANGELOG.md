# Squishies 61.4.0 (build 61400)

## Profile & Settings rework (Clash Royale x Archero kit)
- Profile: hero card (avatar + level badge, title ladder, XP progress bar with ARIA, lifetime XP, coin/gem/streak pills), "Your Garden" 6-stat grid, My Collection strip (5 featured Squishies, grade badge + level, tap for details), Personal Bests 2x2 + weekly line, 4 milestone badges with mini progress bars, chunky action buttons, note.
- Settings rebuilt as ribbon cards: Audio (sound switch + volume slider with value pill), Display & Performance (3-button segment backed by the saved mode), Feedback & Accessibility, Data & Privacy, App Updates (native only), Help & About (How to play row, Privacy policy, About). Every value is synced from the save whenever the tab opens.
- 17 audited bugs/gaps fixed (see docs/BUGFIXES_61.4.0.md): stale header version, performance mode now has a real effect, pause-menu volume panel un-deaded, volume aria/CSS fill, tab switch re-sync, profile edit status role, focus/scroll preservation, legacy CSS fights.

## First-run tutorial
- 4 guided steps on a fresh save: How to play -> Open your Starter Chest -> spend the 1,200-coin starter loot on a Shop Squishy -> press PLAY and start a match.
- Skippable on every step, stored in save.firstRunTutorial; returning saves are marked done and never see it.

## 3D button icons
- New sticker-style inline SVG icon set (3-tone shading, ink outline, soft drop shadow) across bottom nav, home rail buttons, Profile/Settings tabs, settings ribbons and profile panels.

## Dev tooling (dev build only — see docs/DEV_REMOVAL.md)
- Hidden Developer settings panel: Settings tab -> tap the "Player center" heading 7 times (or long-press 1.2 s). State overview, raw save, cheats, tutorial replay, fresh save, reload. Fully catalogued for removal.

## Phone layout fix
- Edge-to-edge frame coloured dark navy (#1A2A66) with light status/nav icons (no more white strips / invisible status icons).
- Bottom dock icons restored to 27/34 px and the raised PLAY button fits inside the viewport; the tutorial card now sits clear of PLAY.
