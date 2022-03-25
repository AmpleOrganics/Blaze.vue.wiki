# Publishing

## Requirements

1. You must have an account on [NPM](https://www.npmjs.com/) with 'Authorization and Publishing' two-factor authentication enabled, and be assigned as a maintainer of the [blaze-vue](https://www.npmjs.com/package/blaze-vue) package
2. you must be logged into npm via your terminal using `npm login` (`yarn publish` should ask for your password/2FA, if you're using that)
3. have the code ready to publish with the version in package.json and changelog appropriately changed

## Publish

In the package.json there is a "pre-publish" command. Think of this as a place to run your build command as needed. When you run the publish command it will know what to do based on this command.

1. Push the git tag in the format of `vx.y.z` (eg `v1.2.3`) where x is major version, y is minor and z is patch. Ideally the versioning follows [semver](https://semver.org/) aka Semantic Versioning

2. Make sure your local clone is clean, or preferably clone into a separate directory that is used only for building.

3. Check out the tag that you pushed locally, then run `yarn publish`. If it asks for a new version, make sure it matches the version number you already used for your git tag and in package.json.

Congrats 😅😅😅😅


## Possible Improvements

- integrate build process into CD where a tag is pushed a commit would bump the version/publish the package