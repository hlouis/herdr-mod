# agents-menu: a right-click menu on Herdr's agents list

Herdr's Agents list with a right-click menu on every agent and sub-agent row:

- **Copy address**: the agent's herdr-core address (`t2z`, or `vps/t7` on
  another machine), ready for `hc read`, `hc send`, `hc wait`.
- **Pin to the top** / **Unpin** (agents only; sub-agents have no pane).
- **Peek**: shows its terminal over the current tab.
- **Kill…**: ends its program, after a confirm dialog.

Everything else is the agents part of Herdr's `sheet-side` mod as it ships.

## Requirements

- The Herdr app. The mod is a copy of Herdr's `sheet-side` mod (version in
  `cloned_from` in `mod.json`); later changes to `sheet-side` don't reach it.

## Install

```sh
cp -R mods/agents-menu ~/.config/herdr-app/mods/
```

Then, in your own layout (Herdr's are read-only: `layout.clone` one first),
point the agents block at it:
`"content": { "mod": "agents-menu", "props": { "part": "agents" } }`.
The [glab](../glab/) layout already does.

## Built from

The mod is the cloned `sheet-side`; only its agents part is used. `agents.js`
hooks `on_mouse_down("right")` onto the agent, helper and rail rows. `menu.js`
draws the menu: the mod opens a copy of itself as a popup with props
`{ agentMenu: address }`, as `sheet-side` does with `{ menu }` for its own
menus. Kill goes through Herdr's `confirm` mod.
