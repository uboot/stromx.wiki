**Note:** For historical reasons the name of the _stromx_ repository is still _stream_. This is reflected in the instructions below.

**Note for stromx-studio:** The guide is also applicable for the repository of _stromx-studio_. Again the name of this repository (_stromx-gui_) is different from the name of the current product. To obtain the sources of _stromx-studio_ and commit changes to them simple replace _stream_ by _stromx-gui_ in all instructions below.

# Get a personal repository

Create a personal gitorious account and create a remote clone of either the [_stream_](http://gitorious.org/stream) or the [_stromx-gui_](http://gitorious.org/stromx-gui) repositories using the web interface (i.e. the button "Clone repository"). For unknown reasons every user is advised to choose a nickname which is somehow connected to submarines. Replace _submarine_ in the instructions below with your _nickname_.

If you are familiar with _git_ it is obviously okay to use any other git server to host your personal repository and to skip the sections below.

# Clone your repository

    > git clone git@gitorious.org:~submarine/stream/submarines-stream.git
    > cd submarines-stream

# Working directory

Always change to the source directory before entering any of the following commands
    > cd src/submarines-stream

# Pulling from your remote repository
    > git pull

# Pushing to your remote repository

First, this step has only to be done once for each new local repository:
    > git remote set-url --push origin git@gitorious.org:~submarine/stream/submarines-stream.git

Optionally, add, delete or move files:
    > git add some_file.txt
    > git mv a_file.txt b_file.txt
    > rm old_file.txt

Commit the changes:
    > git commit -a -m"Commit message"
    > git push

# Merging from the main repository

This step has only to be done once for each new local repository:
    > git remote add stream git://gitorious.org/stream/stream.git

Merge the changes and push the merge:
    > git fetch stream
    > git merge stream/master
    > git push

# Pushing to the main repository

This command pushes all pending changes to the main repository (i.e. stream):

    > git push git@gitorious.org:stream/stream.git

