# filesure.in CIN & LLPIN Checker

A single-page, browser-based checker for the structure of Indian Corporate Identity Numbers (CINs) and Limited Liability Partnership Identification Numbers (LLPINs). Built as a standalone `index.html` with no build step.

## Features

- Check multiple identifiers, one per line.
- Normalize surrounding whitespace and lowercase input.
- Validate CIN segment lengths and patterns, incorporation year, state/UT codes, NIC industry divisions, and company category codes.
- Validate standard hyphenated LLPINs and accept unhyphenated `AAA1234` input with a formatting note.
- Decode CIN listing status, state/UT, incorporation year, and recognized company category codes in results and exports. LLPINs clearly show fields that are not encoded in an LLPIN.
- Identify duplicate entries, show warnings, search and filter results, and paginate large batches.
- Inspect the character-by-character structure of CINs and LLPINs.
- Export the displayed results to CSV or copy them as JSON.
- Keep validation in the browser; this page does not send entered identifiers to an application server.

## Run locally

Open `index.html` in a modern browser. No package installation, build, or server is required.

## Deploy

### Vercel

Import this public GitHub repository into Vercel and deploy the repository root. The site is static; no build command or output directory is needed. If the repository is already connected, pushing a commit to the production branch should trigger a deployment.

### GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select the `main` branch and `/(root)` folder, then save. GitHub Pages will show the published URL after deployment.

## Important limitations

- **“Valid Format” means structural checks passed only.** It does not confirm that an identifier is registered, active, correctly named, or current. Verify information using the live MCA21 registry before relying on it.
- State/UT codes and company category codes are accepted using the lists in the page. Some codes are historical or have naming variations (for example `TG`/`TS`, `UK`/`UT`, and `OD`/`OR`); acceptance is not evidence that a code is current for a particular record.
- NIC division descriptions are informational and limited to the divisions included in the page.
- Tailwind CSS and the Inter/JetBrains Mono fonts are loaded from external CDNs, so styling and web fonts require an internet connection.

## License

No license has been specified. Add a license if you intend to permit reuse or redistribution.
