Procedure to release new version of lontra-harvester artifact.

## Checklist
* Ensure everybody has committed their files targeted to be included in this release
* Update HISTORY.md
* Make sure you can push to GitHub [without entering your password](https://help.github.com/articles/set-up-git/#next-steps-authenticating-with-github-from-git).
* Set up a SSH key for [remote access to/from github](https://help.github.com/articles/generating-ssh-keys/)

## Procedure
1. Checkout 'master' branch
1. Merge 'dev' branch into 'master'
1. Push to GitHub
1. From command-line:
```bash
mvn release:clean release:prepare-with-pom
mvn release:prepare
```
For now we only use the `maven-release-plugin` to handle the Git tag and version.

## Prepare for next development iteration
The Maven release-plugin will update the version in the `pom.xml` file on 'master'. We need to merge it back to our 'dev' branch.

1. Checkout 'dev' branch
1. Merge 'master' branch into 'dev'
1. Push to GitHub