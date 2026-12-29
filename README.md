# Mech Walk Animation for Blender

A Python script that procedurally animates a humanoid mech walking (and running) in Blender.

## Features
- Walk cycle with footstep impacts and body motion
- Optional transition from walking to running
- Finger and wing animation
- Automatic floor and follow camera with shake

## Requirements
- Blender
- An armature using `ValveBiped.Bip01_` bone names, with `Foot.001` foot bones

## Usage
1. Open your model in Blender.
2. Set `ARMATURE_NAME` to the name of your armature.
3. Open the script in the Scripting workspace and click Run Script.
4. Press Space to play the animation.

**Warning:** the script clears the armature's existing animation and replaces any object named `Pavimento`.
