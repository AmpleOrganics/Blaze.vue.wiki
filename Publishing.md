# Publishing

## Requirements

1. You must have access to the NPM registry and have rights to the org
2. you must be logged into npm via ur terminal using `npm login` 
3. have the code ready to publish with the versions and changelog appropriately changed

## Publish

In the package.json there is a "pre-publish" command. Think of this as a place to run ur build command as needed. When you run the publish command it will know what to do based on this command.

1. Push the tag in the format of `vx.y.z` where x is major version, y is minor and z is patch. Ideally the versioning follows [semver](https://semver.org/) aka Semantic Versioning

2. checkout the tag that you pushed locally, then run `npm publish`.

Congrats 😅😅😅😅


## Possible Improvements

- integrate build process into CD where a tag is pushed a commit would bump the version/publish the package