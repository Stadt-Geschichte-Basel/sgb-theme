# Quarto Theme for Stadt.Geschichte.Basel

This Quarto theme provides the official branding and styling for projects of Stadt.Geschichte.Basel.

[![GitHub issues](https://img.shields.io/github/issues/Stadt-Geschichte-Basel/sgb-theme.svg)](https://github.com/Stadt-Geschichte-Basel/sgb-theme/issues)
[![GitHub forks](https://img.shields.io/github/forks/Stadt-Geschichte-Basel/sgb-theme.svg)](https://github.com/Stadt-Geschichte-Basel/sgb-theme/network)
[![GitHub stars](https://img.shields.io/github/stars/Stadt-Geschichte-Basel/sgb-theme.svg)](https://github.com/Stadt-Geschichte-Basel/sgb-theme/stargazers)
[![Code license](https://img.shields.io/badge/Code_License-AGPL--3.0--or--later-orange.svg)](https://github.com/Stadt-Geschichte-Basel/sgb-theme/blob/main/LICENSE-AGPL.md)
[![Data license](https://img.shields.io/badge/Data%2FContent_License-CC%20BY%204.0-lightgrey.svg)](https://github.com/Stadt-Geschichte-Basel/sgb-theme/blob/main/LICENSE-CCBY.md)
[![Live Usecase](https://img.shields.io/badge/Live_Usecase-Stadt.Geschichte.Basel-3a1e3e)](https://dokumentation.stadtgeschichtebasel.ch)

[![DOI](https://zenodo.org/badge/1066687287.svg)](https://doi.org/10.5281/zenodo.24786116)
[![Software Heritage](https://archive.softwareheritage.org/badge/origin/https://github.com/Stadt-Geschichte-Basel/sgb-theme/)](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/Stadt-Geschichte-Basel/sgb-theme)

## Archive and reuse

This theme gives Quarto sites the Stadt.Geschichte.Basel branding and style.

- **Status:** The project closes on 31 December 2026. This repository is a read-only archive.
- **Final release:** [v1.0.0](https://github.com/Stadt-Geschichte-Basel/sgb-theme/releases/tag/v1.0.0). Concept DOI: [10.5281/zenodo.24786116](https://doi.org/10.5281/zenodo.24786116). Documentation commits on `main` after the release do not change the release.
- **Get:** Download the release from GitHub or Zenodo. Forks are allowed under the licences below. The command `quarto add Stadt-Geschichte-Basel/sgb-theme@v1.0.0` installs the tagged release only.
- **Cite:** Use [CITATION.cff](CITATION.cff).
- **Install and use:** See [Usage](#usage).
- **Dependencies and limits:** Quarto and the licensed Euclid Circular B fonts are external. See [Licensing](#licensing). The theme is for Stadt.Geschichte.Basel sites.
- **Accessibility:** Contrast, focus, and responsive behaviour of the rendered theme are not audited as a whole. The tests in `tests/` are not a WCAG audit. Output accessibility depends on content. See the [documentation platform statement](https://dokumentation.stadtgeschichtebasel.ch/products/interna/barrierefreiheit/) and the [shared statement](https://github.com/Stadt-Geschichte-Basel/.github/blob/main/ACCESSIBILITY.md).
- **Support:** There is no maintenance or support after closure. You can write to info@stadtgeschichtebasel.ch. The address works until about end of 2031. A response is not guaranteed. See [SECURITY.md](SECURITY.md).

## Usage

**This theme is intended for official Stadt.Geschichte.Basel projects only.**

To use this theme in your Quarto project, you can add it from the GitHub repository:

```bash
quarto add Stadt-Geschichte-Basel/sgb-theme@v1.0.0 --no-prompt
```

This command will download the extension files to your project's `_extensions/` directory.
To activate the theme, add the following to your `_quarto.yml`:

```yaml
format:
  sgb-theme-html: default
```

Below is a comprehensive example of a `_quarto.yml` file that demonstrates how to configure a website project with this theme. This setup includes a navbar with a logo, a favicon, and other recommended options for a Stadt.Geschichte.Basel project.

```yaml
project:
  type: website
  title: 'SGB Project Title'

website:
  site-url: https://dokumentation.stadtgeschichtebasel.ch/sgb-theme/

  # Branding
  favicon: _extensions/Stadt-Geschichte-Basel/sgb-theme/favicon.png
  navbar:
    logo: _extensions/Stadt-Geschichte-Basel/sgb-theme/assets/img/logo.svg
    logo-alt: 'Stadt.Geschichte.Basel Logo'
    tool-collapse: true
    left:
      - href: index.qmd
        text: Home
      - href: about.qmd
        text: About

  # SEO and Social Cards
  open-graph: true
  twitter-card: true

  # Navigation and UI
  repo-actions: [edit, issue]
  page-navigation: true
  bread-crumbs: true
  back-to-top-navigation: true

  # Search configuration
  search:
    show-item-context: true
    type: overlay

format:
  sgb-theme-html: default
```

> [!WARNING]
> **GitHub Actions Workflow Configuration**
>
> If your project uses GitHub Actions for publishing (e.g., `.github/workflows/quarto-publish.yml`), you must ensure the output format in the workflow matches the format specified in your `_quarto.yml`.
>
> For example, if you use `sgb-theme-html` as shown above, your workflow's render step should specify:
>
> ```yaml
> - name: Render Quarto Project
>   uses: quarto-dev/quarto-actions/render@v2
>   with:
>     to: sgb-theme-html # Must match the format in _quarto.yml
>     path: test
> ```
>
> Mismatched formats will cause the build to use the wrong theme or fail entirely.

### Assets

The theme includes all required assets which are automatically copied to your site output:

1. **Logo**: `_extensions/Stadt-Geschichte-Basel/sgb-theme/assets/img/logo.svg` - The Stadt.Geschichte.Basel logo for the navbar.
2. **Fonts**: Euclid Circular B web fonts (Regular, Medium, Semibold).
3. **Favicon**: `_extensions/Stadt-Geschichte-Basel/sgb-theme/favicon.png` - Site favicon.

As shown in the example `_quarto.yml` above, you should reference the `logo` and `favicon` from the `_extensions/Stadt-Geschichte-Basel/sgb-theme/` directory in your project's configuration. These assets are bundled with the extension and will be automatically available in your rendered site. No manual copying is required.

## Development & Testing

This repository includes a comprehensive test suite to validate the theme functionality:

### Running Tests

```bash
# Install dependencies
pnpm install

# Run tests (builds test site and validates output)
pnpm test

# Preview test site
pnpm run preview

# Build test site only
pnpm run build
```

### Test Structure

- `test/` - Test Quarto project demonstrating theme features
- `tests/` - Test scripts that validate generated HTML output
- `playwright.config.js` - Configuration for browser-based testing (optional)

The test suite validates:

- Basic HTML structure and navigation
- Theme-specific features (fonts, styling)
- Multi-page functionality
- Code highlighting and table of contents generation

### Extension Structure

```
_extensions/
└── sgb-theme/
    ├── _extension.yml      # Extension metadata and configuration
    ├── _theme.scss         # SCSS theme variables
    ├── styles.css          # Custom CSS including @font-face declarations
    ├── favicon.png         # Site favicon
    └── assets/             # Additional theme assets
        ├── fonts/          # Euclid Circular B web fonts
        └── img/            # Logo and images
```

### Font Configuration

The theme uses **Euclid Circular B** as the main font. The font configuration consists of two parts:

1. **@font-face declarations** in `styles.css` that load the font files from `assets/fonts/`
2. **mainfont setting** in `_extension.yml` under `formats: html:` that applies the font to the document

The theme includes three font weights:

- Regular (400)
- Medium (500)
- Semibold (600)

## Versioning

We use [SemVer](http://semver.org/) for versioning. The available versions are listed in the [tags on this repository](https://github.com/Stadt-Geschichte-Basel/sgb-theme/tags).

## Authors and acknowledgment

- **Moritz Twente** - _Initial work_ - [mtwente](https://github.com/mtwente)
- **Moritz Mähr** - _Enhancements_ - [maehr](https://github.com/maehr)

See also the list of [contributors](https://github.com/Stadt-Geschichte-Basel/sgb-theme/graphs/contributors) who contributed to this project.

## Licensing

### Fonts

The theme uses the "Euclid Circular B" font family. Neither AGPL nor CC BY covers the fonts. The project holds a licence for its own use. Third parties need their own licence. For more information, please see [Swiss Typefaces](https://www.swisstypefaces.com/fonts/euclid/).

### Code

The code in this repository is released under the GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later) - see the [LICENSE-AGPL](LICENSE-AGPL.md) file for details. By using this code, you agree to make any modifications available under the same license.

### Data and Content

The data in this repository is released under the Creative Commons Attribution 4.0 International (CC BY 4.0) License - see the [LICENSE-CCBY](LICENSE-CCBY.md) file for details. By using this data, you agree to give appropriate credit to the original author(s) and to indicate if any modifications have been made.
