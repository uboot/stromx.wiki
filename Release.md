# Release a tagged version

## Git

    git branch --checkout 0.x.0

## On branch

Update `rpm/stromx.changes`.

## On master

    git checkout master

Increase version in the following files:

    CMakeLists.txt
    debian/changelog
    rpm/stromx.spec





