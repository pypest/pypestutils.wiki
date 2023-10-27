Here are the steps to publishing a new release.

Prepare local `develop` branch:
```bash
git fetch origin
git checkout develop
git pull
```

Decide to increment either the major, minor and/or micro version numbers. Most of the time this will be the minor number. Now create a release branch based on the new version:
```bash
git branch rel-0.2.0
git checkout rel-0.2.0
```

Merge everything from `develop`, keep default "Merge ..." message:
```bash
git merge -X theirs origin/develop
```

Edit `pypestutils/version.py` like this:
```diff
- __version__ = "0.1.1.dev0"
+ __version__ = "0.2.0"
```

Edit `CHANGELOG.md` following [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) as a guideline. To help populate changelog items, see https://github.com/pypest/pypestutils/compare/v0.1.0...develop using the previous version as a reference.

Create a commit for the release:
```bash
git add pypestutils/version.py
git add CHANGELOG.md
git commit -m "Release 0.2.0"
git push origin rel-0.2.0
```
On GitHub, create a new pull request, which should look like this:

![Screenshot from 2023-10-27 12-39-33](https://github.com/pypest/pypestutils/assets/895458/503d76f0-1ca5-41c3-bd3c-d7941d656754)

Make sure tests pass, and (if needed) get feedback from others if the changelog looks ok. When ready, click "Squash and merge" should be good to go.