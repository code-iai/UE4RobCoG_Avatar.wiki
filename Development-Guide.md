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
# Using the ROS integration
## Setting up the UE4 Project
To use UROSBridge from multiple Actors while preserving only one instance of the ROSBridgeHandler, we use a special GameInstance class. This GameInstance will also keep configuration parameters that might be specific to your PC, for example where your rosbridge is running. 

To set the GameInstance up, please follow this documentation: https://github.com/robcog-iai/UROSBridge/blob/master/Documentation/HandlerInGameInstance.md .

**Warning: When you create the GameInstance Blueprint, please call it "MyROSGameInstance" and put it into Content/ThirdPersonCPP/Blueprints to comply with the settings in the repo.**

## Messages for the Avatar on the ROS-side
The necessary service and message definitions to interface the Avatar are located in the following repo: https://github.com/code-iai/iai_avatar_msgs .
Please clone this repo into the src/ folder of your catkin workspace and build it.

## Starting the ROS processes
When you've finished all the steps mentioned above, you still have to start the necessary ROS processes before hitting Play in UE4.
On your ROS machine, please start a rosbridge with:
```
roslaunch rosbridge_server rosbridge_websocket.launch
```
# Maps in UE4
Since maps can not be merged easily, we have to share the same main map. Some guidelines on that:
* Don't directly use the map from the RobCoG repository, but rather make a copy of that and work from there. This is especially important for UE4 Updates, where changes in the map might happen.
The copy should be in the Content Browser of Unreal, not in your file manager/explorer! Otherwise you get an error that your asset is not unique.
* If you only want to experiment with certain features that touch a map file, consider making a copy of a map for your experiments.

# Using Splines for Path Following
This is meant for the AI controlled Avatar. The following is a short tutorial on how to properly setup Splines so they can be used for path following.
* To add a Spline into the level just go to ```Content/ThirdPersonCPP/Blueprints/AI_BP``` into the Content Browser and drag and drop the _LevelSpline_ class as many times as you need Splines in the level.
* To create a path with the Spline first go into the level, select the corresponding spline and drag it to the initial desired location (normally at floor level). Then to define the path, drag the next point to the next desired location. If you need more points right click the latest point and select ```Duplicate spline point``` and then you can drag this to the next desired location. To modify the curves you can move the red squares that appear on every point's tangents. 
* Finally go into the Detail's section of your Spline and add a Tag (Without any space in the Name) to this Actor. You will specify this Tag Name in the ```follow <Spline Name>``` command for your  AI controlled Avatar.
* Considerations:
  * When executing the ```follow <Spline Name>``` command the Avatar will be moved to the location on the Spline that is closest to its current location. So make sure to place and call for Splines in a sequential and continuous manner based on the immediately previous Avatar's location.
  * After finishing a Path the Avatar will be glued to the Spline for 2 seconds. This will give you room for running _turn in place_ animations without deviating from the final point. So make sure to run these animations right after finishing a path unless a minor deviation from the final point is not important in your scenario.