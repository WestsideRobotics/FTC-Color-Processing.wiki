# FTC Color Processing - Introduction

<!-- 
This text does not appear at the published wiki.
v01 9-5-2024 started first draft
v02  9-12-2024
v03 9-15-2024 - add credits
v04 9-6-2025 - accommodate added page on round blobs, and other SDK updates


ftcdocs-private
v01 9-17-24 activate internal links

changed 3 titles to colon from hyphen, which was a special encoded character
to be distinct from the plain hyphen used to designate a space.
/FIRST-Tech-Challenge/ftcdocs-private/wiki/Color-Locator-%E2%80%90-Explore

9-17-24 change 3 links to parentheses from colon, prevents git sync to Windows
9-17-24 move Color Blob Concepts to its own page, after Color Sensor

9-28-24 post original content at WestsideRobotics repo
-->

## Overview

FTC software includes some **Color Processing** features from OpenCV, a popular and powerful open-source library for vision processing.

Introduced with INTO THE DEEP and updated for DECODE, these features will help FTC teams **identify colors** and **process color blobs**, useful in any game requiring color and shape recognition.

Here's the outline of this tutorial's 8 pages:
- **Introduction**
- [Color Sensor](Color-Sensor)
- [Color Blob Concepts](Color-Blob-Concepts)
- [Color Locator (Discover)](Color-Locator-(Discover))
- [Color Locator (Explore)](Color-Locator-(Explore))
- [Color Locator (Challenge)](Color-Locator-(Challenge))
- [Color Locator (Round Blobs)](Color-Locator-(Round-Blobs))
- [Color Spaces](Color-Spaces)


Much credit to developer and Sample OpMode author [**@gearsincorg**](https://github.com/gearsincorg), EasyOpenCV developer [**@Windwoes**](https://github.com/Windwoes), FTC Blocks developer [**@lizlooney**](https://github.com/lizlooney), and the open-source team at [**OpenCV**](https://opencv.org/).

## Compatibility

This software includes two Color Processors, each compatible with the FTC VisionPortal introduced in 2023.  These processors can run alongside an AprilTag processor, and replace the TensorFlow processor (removed in 2024).

These processors can be used on the usual FTC cameras:

- any UVC-compatible webcam

- the built-in camera of an FTC-supported Android phone (as Robot Controller)


This does **not** include vision sensors such as HuskyLens and LimeLight 3A, which do not use the FTC VisionPortal.

## Two Processors

The software includes these processors:

- **Color Sensor** - detects the color of a specified zone in the camera's view

- **Color Locator** - gives detailed info on clusters of a specified color, in a specified zone

This tutorial has a [Color Sensor](Color-Sensor) page, showing how to use the Sample OpMode called `ConceptVisionColorSensor`.

For the **Color Locator** processor, the color "clusters" are called **Blobs**.  As listed above, this tutorial offers one page on Color Blob Concepts, and four pages covering the Sample OpModes called `ConceptVisionColorLocator_Rectangle` and `ConceptVisionColorLocator_Circle`.

The Sample OpModes are available in **FTC Blocks**, and in **Java** for use in OnBot Java or Android Studio.  Each programming section of this tutorial has a Blocks tab and a Java tab.

## Next Steps

Time to get started!

Following this tutorial in order, first try the Sample OpMode for [Color Sensor](Color-Sensor).

Then read about **Color Blob Concepts**, and try the **Color Locator** Sample OpModes.

Soon you'll be ready to add one or both features to your Autonomous OpModes -- perhaps even to help automate your TeleOp!

============

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>
