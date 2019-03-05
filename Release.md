Release guidelines
-----------------------

- release is prepared in the master-dev branch. Then the master-dev is merged on master branch, and the correspond tag is added on the master branch
- we try to release Faust and FaustLive together at the same time, to keep version coherency in the compilation chain
- all _install_ and _changelog_ file (for FaustLive and faustgen~) have to be checked for version number coherency before creating the binary packages
- the release changelog has three _new/deprecated/fix_ sections filled using the GIT commit history