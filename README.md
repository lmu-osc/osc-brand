[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21274133.svg)](https://doi.org/10.5281/zenodo.21274133)

# osc-brand Quarto Extension

This extension is intended to be applied to our Quarto projects where we want to apply consistent LMU Open Science Center styling, images, and branding. This extension thus makes use of Quarto's developing `_brand.yml` feature with LMU colors, OSC logos, and some custom typography. The presets in this `_brand.yml` file are then principally applied to any type of Quarto output where the fields are applicable or usable.

The extension provides custom formats for HTML websites, RevealJS presentations, and PowerPoint presentations:

- `osc-brand-html` applies the OSC palette and typography to websites and HTML documents.
- `osc-brand-revealjs` exports branded RevealJS slides with OSC colors, fonts, logos, and presentation defaults.
- `osc-brand-pptx` exports PowerPoint presentations using the OSC reference template.

Formats can be configured in `_quarto.yml`:

```{.markdown filename="_quarto.yml"}
project:
  type: website

format: osc-brand-html

# or, if specifying fields for a RevealJS presentation
# format:
#   osc-brand-revealjs:
#     output-file: slides.html
#     slide-number: true
```

## Installing

```bash
quarto add lmu-osc/osc-brand
```

This will install the extensions under the `_extensions` subdirectory.
If you're using version control, you will want to check in this directory.

## Using

This extension installs a [`brand.yml`](https://posit-dev.github.io/brand-yml/) configuration.

> **Documentation:** Visit the [brand.yml documentation](https://posit-dev.github.io/brand-yml/) for the full configuration reference.
>
> Using brand.yml should not impede localized customizations.

The RevealJS format enables scrollable slides, slide numbers, navigation controls, presentation progress, and automatic external-link previews by default.

The OSC logo is available in Quarto content through the brand logo shortcode:

```markdown
{{< brand logo small >}}
{{< brand logo medium >}}
{{< brand logo large >}}
```

Use `small` for the icon, `medium` for the standard light/dark logo, and `large` for the large logo asset.

## Example

Source code for the templates in action can be found in the `example-*.qmd` files. To see it in action, clone this repo and preview:

```bash
git clone git@github.com:lmu-osc/osc-brand.git
cd osc-brand
quarto preview
```

Or just open the GitHub Pages page for this repo.

_The LMU OSC logos are trademarks and are not granted under this license — they may only be used in accordance with LMU brand guidelines._
