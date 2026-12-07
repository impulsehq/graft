# Releasing

Both packages publish to the public npm registry. `.npmrc` sets `access=public`. Publishing needs an npm account with rights to `impulse-embed-js`, and to create `impulse-embed-react` on its first publish.

1. On an up-to-date `main`, from a clean install:

   ```sh
   npm ci
   npm run build
   ```

   CI runs the same build, type-check and type-definition check on every PR.

2. Check what each package will ship. It should be `dist/` with `.js`, `.esm.js` and `.d.ts` files:

   ```sh
   npm pack --dry-run -w packages/vanilla
   npm pack --dry-run -w packages/react
   ```

3. Publish vanilla first, because the React package depends on `impulse-embed-js` at the published version:

   ```sh
   npm publish -w packages/vanilla
   npm publish -w packages/react
   ```

4. Tag the release, for example `impulse-embed-js@1.1.0` and `impulse-embed-react@1.0.0`, and move the CHANGELOG's Unreleased entries under that release.

Each version can be published only once. Bump the `version` in the package's `package.json`, and the React package's `impulse-embed-js` range if it needs the new vanilla version, before publishing again.
