# magpie-agent-pi-roam

A [Magpie](https://usemagpie.ai/) agent plugin for [Pi Roam](https://docs.earendil.com/pi/latest/roam).

Pi Roam's compatible model providers have no model catalog of their own: models must be listed in `models.json`. This plugin lets Magpie manage that provider and keep its model list in sync with Magpie's catalog, so adding or removing models in Magpie updates Pi Roam without hand editing.

## Install

From GitHub:

```bash
magpie plugin add github:liuweifeng/magpie-agent-pi-roam
```

Or from a local clone:

```bash
magpie plugin add /path/to/magpie-agent-pi-roam
```

Then open Magpie's Agents page and connect **Pi Roam**. Magpie writes `providers.magpie` into:

```text
~/.config/pi/server/default/models.json
```

Other providers already in that file are preserved. Disconnecting Pi Roam in Magpie removes only Magpie's provider.

## Requirements

- macOS Pi Roam installation (the plugin's detection dir is `~/Library/Application Support/Pi/pis/default`)
- Magpie gateway running locally
- Pi Roam default profile (`~/.config/pi/server/default/models.json`)

If models do not appear immediately, restart Pi Roam or reopen its model picker.

## Notes

- The provider uses `openai-completions` against Magpie's `/v1` gateway and Magpie's per-agent gateway key.
- This is a minimal first version: model entries contain `id` and `name`; richer metadata (context window, reasoning, cost) can be added after validating Pi Roam's model schema.

## Topics

Magpie `magpie-plugin` · `magpie-agent` · Pi Roam `pi-roam` · Earendil `earendil` · `magpie` · `llm-gateway`

## License

MIT
