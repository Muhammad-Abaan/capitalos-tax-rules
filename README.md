# CapitalOS tax rules

The official tax rule packs that every copy of CapitalOS downloads to keep its tax calculations current.

- `packs/*.json`: one pack per country and tax year. Each pack holds the slabs, rates, limits and due dates, every value with the section of the law and the source it comes from.
- `manifest.json`: each pack's id, version and SHA-256 hash.
- `manifest.sig`: an Ed25519 signature of `manifest.json`. The app checks it with the public key built into it, then checks each pack's hash and contents. Anything that doesn't match is refused.

## Publishing a change

Don't edit these files by hand: a changed file without a new signature is refused by every app.

1. In the CapitalOS project, edit the pack in `src/data/tax/` and raise its `"version"`. Add a plain-language line to `"changelog"` and update the sources.
2. Run `node scripts/tax-packs.mjs publish <private key> <this folder>`.
3. Commit and push this folder. Apps pick it up within a day.

The private signing key never goes in any repository.

## Bank statement layouts

`layouts/` holds the official bank statement layouts, published the same way and signed with the same key: `layouts/packs/*.json` (each layout names a bank's column headings and which is which, nothing from anyone's statement), `layouts/manifest.json` and `layouts/manifest.sig`.

1. In the project, edit `src/data/layouts/` (a layout suggested in an issue goes in here once checked against a real export) and raise the pack's `"version"`.
2. Run `node scripts/layout-packs.mjs publish <private key> <this folder>/layouts`.
3. Commit and push. Apps check once a day.

Suggest a layout for a bank that isn't recognised by opening an issue (the app's Share a layout fills one in).
