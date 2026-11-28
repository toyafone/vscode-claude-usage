# Releasing

Pushing a version tag builds the extension and creates a **draft** GitHub Release with the VSIX attached. The workflow is `.github/workflows/release.yml`. Publishing to the VS Code Marketplace is a separate, manual step.

## Steps

1. Update `version` in `package.json` and add a `## [X.Y.Z] - YYYY-MM-DD` section to `CHANGELOG.md`. Merge the change to `main`.
2. Check that the latest `main` passes CI, and that the date in the `CHANGELOG.md` section is the day you release. If the date is wrong, fix it and merge first.
3. Get the latest `main`, then tag it and push the tag:

   ```sh
   git switch main
   git pull --ff-only
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

4. Wait for the **Release** workflow to finish, then open the draft release. Check that the VSIX is attached and that the release notes match the `CHANGELOG.md` section.
5. Publish the release, either with the **Publish release** button on GitHub or with:

   ```sh
   gh release edit vX.Y.Z --draft=false
   ```

## When the workflow fails

The workflow stops, and no release is created, if:

- the tag does not match `version` in `package.json`
- the tests fail
- packaging (`vsce package`) fails
- `CHANGELOG.md` has no section for the version
- the tagged commit is not on `main`
- a release for the tag already exists

To try again:

1. Fix the cause in a pull request and merge it to `main`. Tagging again without merging the fix fails for the same reason.
2. Delete the tag, locally and on the remote:

   ```sh
   git push origin :refs/tags/vX.Y.Z
   git tag -d vX.Y.Z
   ```

3. If a draft release was created, delete it too with `gh release delete vX.Y.Z`.
4. Do steps 3 to 5 above again, on the new latest `main`.

Do not delete the tag of a release that has been published. Only delete a tag or a draft that you created by mistake or that belongs to a failed run.

## What the VSIX contains

`.vscodeignore` decides which files are packaged. Developer-only files (`docs/`, `.github/`, sources and tests) are left out. To check the contents locally:

```sh
npm run package
npx vsce ls --no-dependencies
```
