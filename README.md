# Nordslate Fonts

The font for the [Nordslate](https://github.com/sonkarlsen/Nordslate) Home Assistant theme: Schibsted Grotesk in regular (400), medium (500) and semibold (600), Latin characters including æ, ø and å.

![Nordslate with the Schibsted Grotesk font](images/preview.png)

The fonts are embedded in one JavaScript file. Home Assistant serves the file itself, so the font loads without internet and without contacting Google Fonts or any other server.

## Installation

1. Go to **Settings > Marketplace**, choose **Add from link** and paste `https://github.com/sonkarlsen/nordslate-fonts`. Select **Dashboard** if you're asked for the type.
2. Install it. The Marketplace adds it as a dashboard resource automatically.
3. Refresh the browser. In the companion app, use **Settings > Companion app > Debugging > Reset frontend cache**.

### Also on the Settings pages and the sidebar (optional)

A dashboard resource only loads on dashboards. To use the font everywhere in Home Assistant, add this to `configuration.yaml` and restart:

```yaml
frontend:
  extra_module_url:
    - /local/community/nordslate-fonts/nordslate-fonts.js
```

The file checks whether it has already run, so loading it both ways is fine.

### Manual installation

Copy `dist/nordslate-fonts.js` to `/config/www/` and load it with `extra_module_url: - /local/nordslate-fonts.js`.

## Using the font with another theme

Set the font family in your theme:

```yaml
ha-font-family-body: '"Schibsted Grotesk", system-ui, sans-serif'
ha-font-family-heading: '"Schibsted Grotesk", system-ui, sans-serif'
primary-font-family: '"Schibsted Grotesk", system-ui, sans-serif'
```

## License

Schibsted Grotesk is © 2023 The Schibsted Grotesk Project Authors, licensed under the SIL Open Font License 1.1 (see `licenses/OFL.txt`). The small loader around it is MIT licensed (see `LICENSE`).
