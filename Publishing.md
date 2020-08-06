# Publishing

## Requirements

1. You must have an account on https://www.npmjs.com/, be assigned as a maintainer of the blaze-vue package, and have two-factor authentication enabled
2. you must be logged into npm via your terminal using `npm login`
3. have the code ready to publish with the version in package.json and changelog appropriately changed

## Publish

In the package.json there is a "pre-publish" command. Think of this as a place to run your build command as needed. When you run the publish command it will know what to do based on this command.

1. Push the git tag in the format of `vx.y.z` (eg `v1.2.3`) where x is major version, y is minor and z is patch. Ideally the versioning follows [semver](https://semver.org/) aka Semantic Versioning

2. checkout the tag that you pushed locally, then run `npm publish`.

Congrats 😅😅😅😅


## Possible Improvements

- integrate build process into CD where a tag is pushed a commit would bump the version/publish the package