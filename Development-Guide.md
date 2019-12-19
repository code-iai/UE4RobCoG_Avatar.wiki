# Development Guide Intro
This page outlines some general advice on how to work with this repository.
Working with multiple people on a UE4 project that might also incorporate updates from https://github.com/robcog-iai/RobCoG , special care has to be taken.
The code base is originally taken from the **dev-env** branch of the RobCog Repo. To bootstrap *this* repository, we basically copied the master and dev-env branch from the original RobCog Repo in here and started from that.

# General Development Schema
* A general schema to work with git can be found here: https://nvie.com/posts/a-successful-git-branching-model/. We've been inspired by that.
* **Do not touch the master and dev-env branch**
* We usually work on two branches:
  * avatar: This is considered as the "master" branch of the Avatar functionality. It's branched from the "dev-env" branch of the RobCog Repo. This branch should **always** be stable and presentable.
  * avatar-develop:  Here you can develop new features which should be compilable but might still contain some bugs. avatar-develop is branched from avatar and regulary merged with avatar when new, stable features are ready.
* If you develop whole new features which might break stuff for others, please create a feature branch from avatar-develop.

# Getting started / Git Repo
Before you get started, make sure that you have git lfs installed and activated: https://git-lfs.github.com/
After you've done that, simply clone this repository and check out the avatar branch:
```
#git lfs install # Optional, if you just started with git lfs
git clone --recursive git@github.com:code-iai/UE4Avatar.git # or use git clone --recurse-submodules when using git version >=2.1.3
git submodule update --init --recursive
git checkout avatar #to check out the stable branch or:
git checkout avatar-develop # if you want to develop new features
```
# Maps in UE4
Since maps can not be merged easily, we have to share the same main map. Some guidelines on that:
* Don't directly use the map from the RobCoG repository, but rather make a copy of that and work from there. This is especially important for UE4 Updates, where changes in the map might happen.
The copy should be in the Content Browser of Unreal, not in your file manager/explorer! Otherwise you get an error that your asset is not unique.
* If you only want to experiment with certain features that touch a map file, consider making a copy of a map for your experiments.