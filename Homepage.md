## Access the web space

The homepage of the _stromx_ project is currently hosted at github as the project homepage of the _stromx_ main repository. It is in fact located in the branch _gh-pages_ of the repository. Assuming that you have added the _stromx_ main repository as a remote to your local repository you can access this branch as follows:

    > git checkout --track main/gh-pages

Whenever this branch is checked out you can get the current version of the homepage by executing

    > git pull

If _main_ is a pushable remote of your repository (i.e. you have write access to the main repository) you can change the homepage by the following commands:

    > ...change homepage...
    > git commit -a -m"Change some stuff"
    > git push

## Outline

* Title page: "stromx: an open source solution for industrial vision", large section of a screenshot, explanation of the framework, mention licenses (only project with a permissive runtime license)
* Screenshots: stromx-studio (several streams + observer windows); XML stream, C++ file, Python script in cool editor
* Videos: tutorial videos, host at YouTube
* Binaries: link to build service, launchpad, download area
* Support: link to mailing list
* Sources, build, contribute: link to wiki