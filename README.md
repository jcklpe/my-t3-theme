# My T3 Theme
Grove for light mode and a quieter Signal palette for dark mode. Code blocks, file previews, diffs, and the terminal stay dark in both.

![Grove light with a dark TypeScript block and a Nerd Font Zsh prompt showing an eza directory tree](docs/screenshots/grove-light.png)

## Code and terminal
The navy code surface uses green syntax colors. The terminal colors come from Eliver Lara’s [hyper-bloody theme for Hyper](https://github.com/EliverLara/hyper-bloody), via my Tabby setup. The preview pairs a pink cursor and bright ANSI colors with a Nerd Font Powerlevel10k prompt in Zsh and an `eza` directory tree. [My T3 Frontend](https://github.com/jcklpe/my-t3-custom-frontend) applies all 16 terminal colors.

![Signal dark with the same code block, Nerd Font prompt, and eza output](docs/screenshots/signal-dark.png)

## Monaspace Xenon NF
The theme enables Monaspace’s full programming ligature sets and texture healing in code panes. Ligatures join operators such as `=>` and `!==`. Texture healing adjusts glyph shapes so narrow letters leave fewer distracting gaps beside wider ones. Install **Monaspace Xenon NF** locally and choose it as your **Code font** in T3’s Appearance settings. [Monaspace feature guide](https://monaspace.githubnext.com/).

![The same example in Monaspace Xenon NF with OpenType features disabled and enabled](docs/screenshots/monaspace.png)

## Install
In T3 Code, open **Settings → Appearance → Create theme → Import**. Import [my-t3-theme.json](my-t3-theme.json) and select **My T3 Theme**. The JSON works with T3 frontends that support custom theme CSS. Fonts are selected separately in Appearance settings.

## Maintenance
The JSON is the importable source. Keep the two syntax palettes in sync and verify light and dark mode with a plain code fence, a highlighted code fence, a file diff, and terminal output.
