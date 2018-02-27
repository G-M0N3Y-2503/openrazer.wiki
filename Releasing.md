# Only for the maintainer of this software!

## git repo stuff
* `export ver=2.2.0` / `set ver 2.2.0`
* Debian changelog (`dch -v $ver -D xenial -u high`)
* `bumpversion --allow-dirty major/minor/patch`
* `git commit -a -m "Release version $ver"`
* `git tag -s v$ver -m "$ver"`
* `git push`
* `git push origin HEAD:stable`
* `git push --tags`

## github stuff
* Create a release on github with a proper changelog
* Create a xz-compressed archive of the source:
* `git archive v$ver --prefix=openrazer-$ver/ | xz > openrazer-$ver.tar.xz`
* Upload the xz to the binary section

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
* `./UPDATE.sh $ver 1`
* `osc addremove`
* `osc commit`

## Solus stuff
* Message @ikeydoherty on Telegram and tell him ^^

## Void stuff
* update `version` and `checksum` variable
* open a PR in https://github.com/voidlinux/void-packages with the title `openrazer-meta: update to $ver`