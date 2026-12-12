# Project memory

## Product intent & audience

- Browser-based farming game (single-page, game logic lives in `index.html`, ~1,900 lines). Built originally in v0/Vercel; user is continuing that work in Bolt.
- Player character tills soil (hoe), waters crops (watering can), plants seeds (slots 3/4); day/night cycle with sunrise advancing day counter, resetting time/energy, growing watered crops. Sleeping at farmhouse starts next day.
- Audience: casual players of the user's own game project; user iterates via conversational change requests.

## Brand personality & voice

- Playful, game-like; user wants minimal UI noise (dislikes intrusive toasts/messages and jarring visual effects).

## Visual design & UX direction

- Avoid pitch-black screen fades at sunrise; prefer seamless day transitions with the character staying in place.
- Keep an accessory menu (hats, glasses, backpack, cape) — user chose to retain it even though it was a misunderstanding.
- Equipped tool shown via a gold highlight on the tool slot; unequip removes highlight.

## Decisions, constraints & rationale

- Tool equip/unequip: pressing 1 (hoe) or 2 (watering can) toggles equip; while unequipped, tool functions are disabled until re-equipped. Seed slots (3/4) unchanged.
- Character must never respawn/teleport to spawn at sunrise (previously broke player progress); sunrise only advances day, resets time/energy, grows crops.
- Silent auto-save every 20 seconds; no "progress saved" notification (user finds it annoying).
- Previous v0 session confirmed editing `index.html` directly is the intended workflow (game code is not reachable from other files).
- Fixed a pre-existing corrupted quote-escape bug in the game script that broke loading; script now parses cleanly.
- User wants changes targeted at a "v0 branch"; this workspace has no git/branch support — changes go to project files directly, with Bolt Version History used for comparison/restore. Re-flag this if the user asks again about branches.

## Open questions & assumptions

- Assumed "silent auto-save" persists via existing save mechanism (likely localStorage) — confirm persistence scope (per-browser?) if relevant later.
- Whether equip state should persist across auto-saves/page reloads is unspecified.
- Whether other tools/interactions (e.g., seeds) should follow the same equip-toggle pattern is not yet requested.