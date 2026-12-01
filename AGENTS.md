# textfoxy

A Firefox/LibreWolf theme: userChrome/userContent CSS plus a home-manager
module. A fork of textfox with LibreWolf and Sidebery support.

## Layout

| Path | What |
|---|---|
| `chrome/userChrome.css` | browser UI: the list of `@import`s, in load order |
| `chrome/userContent.css` | content pages: sidebery, about, newtab |
| `chrome/defaults.css` | every `--tf-*` variable with its default and a comment |
| `chrome/config.css` | **generated** by the Nix module from `textfoxy.config`, gitignored, never edit |
| `chrome/*.css` | the sheets, one area each (navbar, urlbar, tabs, menus, …) |
| `chrome/content/` | sheets for content processes, `sidebery.css` is the big one |
| `nix/modules/` | the home-manager module and its options |
| `nix/pkgs/default.nix` | the assets package (copies `chrome/` and `user.js`) |
| `user.js` | prefs the theme needs |
| `tf-install.sh` | installer for people without Nix |
| `sidebery-settings.json` | an exported Sidebery config, a sample, not installed |
| `misc/` | screenshots for the readme |

## Rules

- Colors only through `--tf-*`. `defaults.css` derives `--tf-hover`,
  `--tf-select` and `--tf-dim`; don't hardcode a color in a sheet.
- Comments in English, lowercase, and say *why* the rule exists (a browser
  or sidebery quirk, what it replaces). The sidebery sheet is full of them
  and is the style to follow.
- Import order matters: `defaults.css` and `config.css` go last so the user
  config wins. Add a new sheet to the list, never to another sheet.
- `chrome/config.css` is written by the module. Change an option in
  `nix/modules/options.nix` (and the readme) instead.
- `!important` is normal here: user sheets beat author sheets anyway, but
  sidebery sets some variables that only `!important` takes over.
- Sidebery CSS has to work on both 5.7 and older versions: 5.7 wraps the tab
  body in `.main-row`, dropped `--tabs-height` in favor of
  `--tabs-padding`/`--tabs-title-*`, and centers the favicon at `50% - 8px`.
  Keep selectors that match both, or guard the version-specific bit.
- Firefox 158 and later (nova) is the target; the old sidebar paths are
  kept only where `sidebar.revamp` needs them.

## Checks

There are no tests. For a change:

- CSS: copy or link `chrome/` into a **scratch profile**, set
  `toolkit.legacyUserProfileCustomizations.stylesheets = true`, start the
  browser with `--profile`, look. `userContent` sheets are read per page,
  `userChrome` ones only at startup.
- Sidebery: open `moz-extension://<uuid>/sidebar/sidebar.html` in a tab and
  use devtools; the page is themed the same way as the real sidebar.
- A headless Firefox with Marionette is enough for numbers (row height,
  tile boxes, computed opacity): `--headless --marionette`, then
  `WebDriver:ExecuteScript`.
- Nix: `nix build` builds the assets; `nix-instantiate --parse` catches
  syntax; `nixfmt` before a commit (CI runs `nixfmt-tree`).

## Nix module

`nix/modules/home-manager.nix` turns `textfoxy.config` into `config.css`,
writes `user.js` through `extraConfig`, and links `chrome/` into every
listed profile. It installs Sidebery from the `firefox-addons` input.

Gotcha: a content process resolves `userContent.css`'s `@import`s next to
the file the symlink points to, not next to the profile. `config.css` has
to sit in the same store path as `userContent.css` (that is what `chromeDir`
is for), or sidebery loses every color.

The theme reaches a machine as a flake input (`github:Luvrok/textfoxy`), so
a change only lands after a push, `nix flake update textfoxy` and a rebuild.

## Not here

The companion add-ons that the theme's rules assume (`unload-pinned`,
`app-window` for `librewolf-app`, `container-toggle`) live in the dotfiles
repo, under `modules/home/programs/librewolf/`. The theme only provides their
CSS hooks (the `[titlepreface]` blocks, `[web-extension-popup-window]`).

CI (`.github/workflows/nix-format-check.yml`) runs only on `main`, while the
default branch is `master`, so it never runs.
