This page outlines some general advice on how to work with this repository.
Working with multiple people on a UE4 project that might also incorporate updates from https://github.com/robcog-iai/RobCoG , special care has to be taken.
The code base is originally taken from the **master** branch of the robcog-iai/RobCog Repo. To bootstrap *this* repository, we basically copied the master branch from the original RobCog Repo in here and started from that.

# General Development Schema
* A general schema to work with git can be found here: https://nvie.com/posts/a-successful-git-branching-model/. We've been inspired by that.
* **Do not touch the master branch**
* We usually work on two branches:
  * avatar: This is considered as the "master" branch of the Avatar functionality. It's branched from the master branch of the RobCog Repo. This branch should **always** be stable and presentable.
  * avatar-develop:  Here you can develop new features which should be compilable but might still contain some bugs. avatar-develop is branched from avatar and regulary merged with avatar when new, stable features are ready.
* If you develop whole new features which might break stuff for others, please create a feature branch from avatar-develop.

# Getting started / Git Repo
Before you get started, make sure that you have git lfs installed and activated: https://git-lfs.github.com/
After you've done that, simply clone this repository and check out the avatar branch:
```
 # Optional, if you just started with git lfs
  git lfs install                                         

 # To check out the stable branch:
  git clone --recursive -b avatar git@github.com:code-iai/RobCog.git UE4Avatar 

 # If you want to develop new features:
  git clone --recursive -b avatar-develop git@github.com:code-iai/RobCoG.git UE4Avatar

 # Or not in one line:
  git clone https://github.com/code-iai/RobCoG.git UE4Avatar
  git submodule update --init --recursive
  git checkout < avatar | avatar-develop >

 # In case your sub-modules did not checkout with previous commands:
  git submodule foreach git checkout master  # Be careful you may not want all your sub-modules on their master branch
                                             # For example if you want to develop on the UIAIAvatar please do an extra 
                                             # checkout there to avatar-dev
```
# Maps in UE4
Since maps can not be merged easily, we have to share the same main map. Some guidelines on that:
* Don't directly use the map from the robcog-iai/RobCoG repository, but rather make a copy of that and work from there. This is especially important for UE4 Updates, where changes in the map might happen.
The copy should be in the Content Browser of Unreal, not in your file manager/explorer! Otherwise you get an error that your asset is not unique.
* If you only want to experiment with certain features that touch a map file, consider making a copy of a map for your experiments.