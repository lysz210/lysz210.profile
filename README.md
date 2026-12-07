# Lysz210 Custom Data

Public personal information, localization data, and CV assets exposed as a micro-frontend remote module.

## Architecture & Deployment

- **Format:** TypeScript I18n modules compatible with `vue-i18n`
- **Bundling:** Rsbuild with Module Federation
- **Hosting:** Deployed to AWS S3 as a remote entry

## Exposed Assets

- **Localization Data:** Translated personal data structured for `vue-i18n`.
- **CV PDFs:** Pre-compiled resume PDFs generated per supported language.
- **Icons:** Social media icons bundled from Font Awesome (`@fortawesome`).
