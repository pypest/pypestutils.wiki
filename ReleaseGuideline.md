Here are the steps to publishing a new release.

1. Prepare local `develop` branch:
    ```bash
    git fetch origin
    git checkout develop
    git pull
    ```
1. Decide to increment either the major, minor and/or micro version numbers. Most of the time this will be the minor number. Now create a release branch based on the new version:
    ```bash
    git checkout -b rel-0.3.0
    ```
1. Edit the version file `pypestutils/version.py` like this:
    ```diff
    - __version__ = "0.2.1.dev0"
    + __version__ = "0.3.0"
    ```
1. Edit the version file:
    ```bash
    vim pypestutils/version.py
    ```
1. Edit `CHANGELOG.md` following [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) as a guideline. To help populate changelog items, see https://github.com/pypest/pypestutils/compare/v0.2.0...develop using the previous version as a reference.
1. Create a commit for the release:
    ```bash
    git add pypestutils/version.py
    git add CHANGELOG.md
    git commit -m "Release 0.3.0"
    git push origin rel-0.3.0
    ```
1. On GitHub, create a new pull request, which should look like this:<br />
    ![Screenshot from 2023-10-27 12-39-33](https://github.com/pypest/pypestutils/assets/895458/503d76f0-1ca5-41c3-bd3c-d7941d656754)<br />
    Make sure tests pass, and (if needed) get feedback from others if the changelog looks ok. When ready, click "Squash and merge" should be good to go.
1. Merge this release to `main` using the following steps:
    ```bash
    git checkout main
    git pull
    git merge rel-0.3.0
    git push origin main
    ```
1. On GitHub, create a new release, creating a new tag `v0.3.0`, using a title "Pre-alpha release 0.3.0" and content copied from part of `CHANGELOG.md`, which should look like this:<br />
    ![image](https://github.com/user-attachments/assets/25f888e4-3e5b-4da5-bbfc-16fd083f9560)<br />
    Click OK and it should be published on PyPI!
1. Fetch tags, and merge `main` back to `develop` like this:
    ```bash
    git fetch --tags
    git checkout develop
    git pull
    git merge main
    ```
1. Prepare the next phase of development by incrementing the version like this:
    ```diff
    -__version__ = "0.3.0"
    +__version__ = "0.3.1.dev0"
    ```
1. Create one last commit for the develop branch:
    ```bash
    git add pypestutils/version.py
    git commit -m "Post-release 0.3.0"
    git push origin develop
    ```
Done!