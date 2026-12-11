# My T3 Theme
A T3 Code theme with the Grove light palette, a subdued Signal dark palette, larger targets on shared controls, and a dark green code treatment based on Signal from my-website-frontend.

## Install
Import [my-t3-theme.json](my-t3-theme.json) in **Settings → Appearance → Create theme → Import**, then select **My T3 Theme**. If an earlier copy is installed, replace it on import. The theme applies to the bundled and custom frontends that support theme CSS. The syntax palette is shared by Markdown fences, file previews, and diffs. Inline code uses the same dark surface and green foreground.

Thread cards are configured in **Settings → Appearance → Sidebar thread rows**. Keep **Project icon** in the top row, move **Thread title** beside it, and move **Project name** and **Provider** to **Hidden**.

## Maintenance
The JSON is the importable source. Keep both syntax variants in sync and verify changes in light and dark mode with an inline snippet, a plain fence, a highlighted fence, a diff, and the code-block toolbar. Check target sizes and clipping on compact controls after T3 updates. See [AGENTS.md](AGENTS.md) for Project Workflows.
