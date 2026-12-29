# panagora.ai

The static Panagora landing page and a few public resources. There is no build step and nothing to install; the landing page's script is inline.

| Path | What it is |
| --- | --- |
| `index.html` | The landing page. |
| `apps.json` | The cross-promotion catalog that the TVCanvas apps read for their "More apps" screens. Other apps depend on its shape: make additive changes only. |
| `integrations/privacy.html` | Public privacy policy for Panagora Integrations. Keep this path stable. |
| `_templates/legal/` | Starting points for an app's privacy policy and terms pages. See [`_templates/legal/README.md`](_templates/legal/README.md). |

GitHub Pages serves the `main` branch at <https://daniellandi.github.io/panagora.ai/>. A push to `main` republishes it.

This repository is public: nothing private belongs here. Notes for contributors and coding agents are in
[`AGENTS.md`](AGENTS.md).
