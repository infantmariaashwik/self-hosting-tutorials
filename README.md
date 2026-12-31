# FreeHire interactive setup wizard

A portable static tutorial for `tutorial.infantmariaashwik.com/setup-freehire/`.

## Preview and deploy

1. Extract the ZIP and open `setup-freehire/index.html` in a browser.
2. Upload the complete `setup-freehire/` folder to the document root of your website, keeping the help subdirectories and downloadable files.
3. Visit `https://tutorial.infantmariaashwik.com/setup-freehire/`.

No web backend, account, analytics, AI API or runtime server dependencies are required. Tutorial progress is stored in the user's browser, separately for Windows, macOS and Linux. The environment file generator creates random credentials locally and downloads the file; it never includes real credentials in AI-help prompts.

## Make changes

Edit `steps.py` for step content, `template.html` for design, and `setup-freehire/reference.md` for the detailed reference. Then run `python3 build.py`. The builder writes the wizard, complete guide, local Compose override, and one OS-specific Markdown prompt per step.

This tutorial was reviewed against upstream source, but the FreeHire Docker stack and ingestion were not executed here. Test the steps on your own machine before sharing widely; validate upstream changes and source permissions.
