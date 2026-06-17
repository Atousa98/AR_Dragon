## Overview
This project is an Augmented Reality (AR) application developed in Unity that leverages AR Foundation and ARCore to detect real-world 2D images and spawn an interactive 3D dragon model. As a foray into spatial computing and extended reality (XR) development, this application demonstrates core image tracking mechanics combined with intuitive on-screen touch controls. 

Upon scanning the designated target image through an Android device's camera, the application instantiates a fully animated dragon prefab anchored to the image's physical coordinates. Users can subsequently interact with the spawned entity using a UI-based fixed joystick, allowing for smooth locomotion across the X and Z planes while dynamically updating the entity's rotation to face its movement trajectory.

## Features and Mechanics
The core functionality relies on the AR Tracked Image Manager, which constantly analyzes the camera feed against a pre-compiled Reference Image Library. Once a match is found, a custom C# script handles the instantiation of the 3D model, applying necessary positional offsets to ensure the model sits naturally within the AR environment. 

For user interaction, a custom physics-based controller calculates user input from a virtual joystick. This input is translated into Rigidbody velocity to drive the model forward, while quaternion mathematics and trigonometric functions accurately rotate the model's Euler angles along the Y-axis to match the movement vector.

## Technical Requirements
Developing and compiling this application requires Unity Editor version 2021.3.6 LTS to ensure complete compatibility with the specific AR packages utilized. The project specifically relies on AR Foundation (version 4.2.6) and the ARCore XR Plugin to bridge Unity's XR subsystem with Android's native AR capabilities. 

The target deployment platform is Android. Therefore, your Unity installation must include the Android Build Support module, alongside the corresponding Android SDK, NDK tools, and OpenJDK.

## Project Setup and Configuration
To configure the project environment locally, you must first switch the active build platform to Android within the Unity Build Settings. Following this, the graphics API must be set strictly to Vulkan by disabling Auto Graphics API, and Multi-threaded Rendering should be unchecked to maintain stability with ARCore. 

The scripting backend requires adjustment from Mono to IL2CPP, with the target architecture explicitly set to ARM64, as 32-bit architectures are entirely deprecated for modern AR applications. Finally, the ARCore plug-in provider must be activated within the XR Plug-in Management dashboard.

## Scene Architecture
The primary scene discards the standard Main Camera in favor of an AR Session Origin, which inherently carries an AR Camera suitable for spatial tracking. An AR Session object operates alongside it to manage the lifecycle of the AR experience.

A dedicated Reference Image Library holds the source files for the image tracking system. Once configured, a custom component on the AR Session Origin subscribes to the `trackedImagesChanged` event, listening for the moment the target image enters the physical frame to trigger the instantiation process. The user interface consists of a responsive Canvas scaled to standard mobile resolutions, housing the Fixed Joystick prefab that securely transmits horizontal and vertical axis data to the instantiated 3D model.

## Build and Deployment
Deploying the application to a physical device requires an Android smartphone with developer options and USB debugging enabled. Upon connecting the device, the build process compiles the C# scripts via IL2CPP and generates an APK directly onto the device. 

Once launched, the application requests camera permissions, initiates the AR session, and immediately begins searching for the target image. Presenting the physical image to the device camera instantly spawns the 3D dragon, seamlessly transitioning the user from observation to active interaction through the on-screen joystick.
