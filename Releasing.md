# Only for the maintainer of this software!

## git repo stuff
* Debian changelog (`dch -v 2.1`)
* `bumpversion major/minor/patch`
* git tag
* git push --tags
* Push code to both master and stable!

## launchpad stuff
1. Push to stable (Git)
2. Import code on Launchpad (as it syncs every few hours)
https://code.launchpad.net/~openrazer/openrazer/+git/openrazer
3. "Request builds" for stable
https://code.launchpad.net/~openrazer/+recipe/openrazer-stable

## arch stuff
* just update it
* git push

## OBS stuff
* `./UPDATE.sh newversion`
* `osc commit`