---
layout: default-layout
title: UI Configurations - Dynamsoft Label Recognizer Android Edition
description: Learn how to add basic UI elements with Dynamsoft Camera Enhancer Android edition.
keywords: UI Configurations, Android
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
multiProgrammingLanguage: true
enableLanguageSelection: false
---

# UI Configurations

In this article, you will learn:

- How to highlight the text lines
- How to add a clickable torchlight button

## Preparations

UI configuration APIs are all included in the [CameraView]({{ site.dce_android }}auxiliary-api/dcecameraview.html){:target="_blank"} class. All the UI configurations are implemented via the `CameraView` instance. You can use the following steps to get prepared for UI configurations. These steps are also mentioned in the [Camera Enhancer guide]({{ site.dce_android }}guide/guide.html){:target="_blank"}.

```java
import android.graphics.Color;
import android.graphics.Point;

import com.dynamsoft.dce.*;
```

## How to Highlight Recognized Text Lines

Turn on/off the highlight overlay:

```java
// Get the layer first.
DrawingLayer layer = cameraView.getDrawingLayer(DrawingLayer.DLR_LAYER_ID);
// Set the visible property to true or false to control the visibility.
layer.setVisible(true);
```

Set the style of the highlight overlays with a preset style:

```java
// Get the layer first.
DrawingLayer layer = cameraView.getDrawingLayer(DrawingLayer.DLR_LAYER_ID);
// Change the style of the layer.
layer.setDefaultStyle(DrawingStyleManager.STYLE_BLUE_STROKE);
```

Set the style of the highlight overlays with a user-defined style:

```java
// Get the layer first.
DrawingLayer layer = cameraView.getDrawingLayer(DrawingLayer.DLR_LAYER_ID);
// Create a new DrawingStyle via the DrawingStyleManager.
int style = DrawingStyleManager.createDrawingStyle(Color.WHITE, 1.0f, Color.WHITE, Color.WHITE);
// Set the newly created DrawingStyle to the layer.
layer.setDefaultStyle(style);
```

## How to Add a Clickable Torchlight Button

In the `cameraView`, there is a built-in clickable torch button that can control the status of the torchlight. By invoking APIs, you can control the parameters such as position, size and icon of the button.

To display the torch button on the UI:

```java
// If you don't add any styles for the button, the torch will be displayed on the top left corner of the screen.
cameraView.setTorchButtonVisible(true);
```

If you set the position or images to null, they will be set to the default value.

```java
// You can change the position, size, and displayed image of the button.
cameraView.setTorchButton(new Point(50,50),50,50,null,null);
```
