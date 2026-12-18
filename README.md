# Vex for Apps

A Hugo theme for app landing pages. It's a fork of [Vex Hugo](https://github.com/themefisher/vex-hugo) by [Themefisher](https://themefisher.com), tuned for one-page iPhone app sites.

**Status:** just forked. Work in progress.

## Plans

- Works on current Hugo (fixes for removed templates like the old Google Analytics one)
- Self-hosted assets: no outside CDNs, no trackers
- Real dark mode with `prefers-color-scheme`
- Brand color as a site setting
- App page sections: screenshots, features, privacy, support

See `CHANGELOG.md` for what's done.

## Using it

Add it to your Hugo site as a submodule:

```
git submodule add https://github.com/vichudson1/vex-for-apps.git themes/vex-for-apps
```

Then set `theme = "vex-for-apps"` in your site config.

Tip: don't edit theme files. Copy any file you need to change into your site's own `layouts/` or `static/` folder. Hugo uses your copy first, so theme updates stay easy.

## License

Vex for Apps is a fork of [Vex Hugo](https://github.com/themefisher/vex-hugo) by [Themefisher](https://themefisher.com), forked at commit `2a6af81` (August 24, 2019).

- **The original theme** is licensed under [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/). See `LICENSE`.
- **Changes in this fork** (dark mode, Hugo updates, self-hosted assets, and app page features) are licensed under the MIT License. See `LICENSE-MIT`.

If you use this theme, please keep the credit to Themefisher in your site footer.

The original README is kept in `docs/ORIGINAL-README.md`.
