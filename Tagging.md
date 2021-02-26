
### 0. Preamble
We are following semantic versioning (https://semver.org/), which uses the following system:

```
Given a version number MAJOR.MINOR.PATCH, increment the:
MAJOR version when you make incompatible API changes,
MINOR version when you add functionality in a backwards compatible manner, and
PATCH version when you make backwards compatible bug fixes.
```

### 1. Compare the last tag to the current commit 

To help populate the change log (TBD), it is useful to compare directly to the last official tag.

Trick to compare two commits directly, by editing this URL:
https://github.com/legend-exp/pygama/compare/86c6808..ee80959

reference: https://docs.github.com/en/github/committing-changes-to-your-project/comparing-commits


Get the short SHA strings by either looking on the pygama tags page: 
https://github.com/legend-exp/pygama/releases

Or going to git log directly:
```
$ git log
[copy most recent long commit hash]
$ git rev-parse --short ee80959d1944de92defacd5249fbdfb96e64c7a8
```


### 2. Then when you decide you're ready:

Locally, go to ~/dev/pygama_official
Pull all recent changes:
```
$ git pull --all
```

Make sure tags and branches got updated:
```
$ git tag
$ git branch
```

Make a new tag with a comment:
```
$ git tag -a v0.6 -m "include config information from FlashCam"
```

Push the tag to GitHub:
```
$ git push --follow-tags
```

### 3. Then post a message to RocketChat:

@all
 We've synced the dev and master branches again, and accepted several PR's from people, so there is now a new tagged version of pygama, v0.6
https://github.com/legend-exp/pygama/releases/tag/v0.6

You can update a user copy of pygama to this version with:
```
git checkout tags/v0.6
```