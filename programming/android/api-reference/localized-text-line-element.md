---
layout: default-layout
title: LocalizedTextLineElement - Dynamsoft Label Recognizer Android Edition
description: The class LocalizedTextLineElement of Dynamsoft Label Recognizer Android edition represents a localized text line element.
keywords: Localized text line element
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
breadcrumbText: LocalizedTextLineElement
permalink: /programming/android/api-reference/localized-text-line-element.html
---

# LocalizedTextLineElement

The `LocalizedTextLineElement` class represents a localized text line element. It inherits from the `RegionObjectElement` class.

## Definition

*Namespace:* com.dynamsoft.dlr.intermediate_results

*Assembly:* DynamsoftCaptureVisionBundle.aar

```java
class LocalizedTextLineElement extends RegionObjectElement
```

*Inheritance:* [RegionObjectElement]({{ site.dcv_android_api }}core/intermediate-results/region-object-element.html) -> LocalizedTextLineElement

## Methods

| Method | Description |
| ------ | ----------- |
| [`getCharacterQuads`](#getcharacterquads) | Returns the `Quadrilaterals` for each character in the text line. |
| [`getRowNumber`](#getrownumber) | Returns the row number of the text line, starting from 1. |
| [`setLocation`](#setlocation) | Sets the location of the text line. |

The following methods are inherited from the `RegionObjectElement` class:

| Method | Description |
|------- |-------------|
| [`getLocation`]({{ site.dcv_android_api }}core/intermediate-results/region-object-element.html#getlocation) | Returns the location of the region object, represented as a quadrilateral. |
| [`getReferencedElement`]({{ site.dcv_android_api }}core/intermediate-results/region-object-element.html#getreferencedelement) | Returns the referenced element that supports the capturing of this element. |
| [`getType`]({{ site.dcv_android_api }}core/intermediate-results/region-object-element.html#gettype) | Returns the type of the region object element, defined by the enumeration [`EnumRegionObjectElementType`]({{ site.dcv_android_api }}core/enum/region-object-element-type.html). |
| [`getImageData`]({{ site.dcv_android_api }}core/intermediate-results/region-object-element.html#getimagedata) | Returns the original image that produces this element. |



### getCharacterQuads

Returns the `Quadrilaterals` for each character in the text line.

```java
Quadrilateral[] getCharacterQuads()
```

**Return value**

The `Quadrilaterals` for each character in the text line.

### getRowNumber

Returns the row number of the text line, starting from 1.

```java
int getRowNumber()
```

**Return value**

The row number of the text line.

### setLocation

Sets the location of the text line.

```java
int setLocation(Quadrilateral location)
```

**Parameters**

`location`: The location of the text line, represented as a [`Quadrilateral`]({{ site.dcv_android_api }}core/basic-structures/quadrilateral.html).

**Return value**

Returns 0 if successful, otherwise an error code.
