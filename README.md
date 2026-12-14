# My T3 Theme
A T3 Code theme with the Grove light palette, a subdued Signal dark palette, larger targets on shared controls, and a dark green code treatment based on Signal from my-website-frontend.

## Install
Import [my-t3-theme.json](my-t3-theme.json) in **Settings → Appearance → Create theme → Import**, then select **My T3 Theme**. If import reports a duplicate and your app does not offer to update it, remove the earlier copy and reimport. The theme applies to the bundled and custom frontends that support theme CSS. The dark syntax palette is shared by Markdown fences, file previews, and diffs; inline code falls back to T3's default appearance styling while keeping your configured code font (`Monaspace Xenon NF`).

Thread cards are configured in **Settings → Appearance → Sidebar thread rows**. Keep **Project icon** in the top row, move **Thread title** beside it, and move **Project name** and **Provider** to **Hidden**.

## Code and terminal
Code-block language icons inherit Signal green. The block-level wrap button is hidden and T3 follows its configured wrap preference. The terminal surface, text, cursor, and selection use Tabby’s hyper-bloody palette in both appearances. Side-panel source and diffs use the dark code colors through the theme. My T3 Frontend reads the theme’s 16 ANSI colors.

## Maintenance
The JSON is the importable source. Keep both syntax variants in sync and verify changes in light and dark mode with an inline snippet, a plain fence, a highlighted fence, a diff, and the code-block toolbar. Check target sizes and clipping on compact controls after T3 updates. See [AGENTS.md](AGENTS.md) for Project Workflows.
