Aflow release-branch management is a subject to change.

For now release branches are started from [[iteration]] base via `git af start` and filled with [[topic]]s via `git af merge`. Example: 

    git af start Release_1.0
    git af merge --all --source master # take all topics got into master
    git af revert TopicA # but not TopicA

Time pasess and developers published some fixes for their [[topic]]s, so newer versions of topics appeared in develop. To make a maintenance release with those fixes use:

    git af start Release_1.0.1
    git af merge --all --source Release_1.0 # TopicA will be excluded automatically since it's reverted
    git af merge --update --source develop
