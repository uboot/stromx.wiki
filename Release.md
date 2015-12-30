# Release version 0.x.y

## Git

    git branch --checkout 0.x.y

## On branch

Update `rpm/stromx.changes`.

    git push github 0.x.y

## On master

    git checkout master

Increase version in the following files:

    CMakeLists.txt
    debian/changelog
    rpm/stromx.spec

## Launchpad

Import the new branch, change the recipe `stromx-stable`.

## OpenSUSE build service

Update `revision` and `versionprefix` of `_service` in `stromx-stable`. Update `versionprefix` of `_service` in `matzfuchs`.

## Github

    git tag -a -m"0.x.y" 0.x.y
    git push github 0.x.y

Create release in Github.





