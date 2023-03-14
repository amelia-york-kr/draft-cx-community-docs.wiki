title: "Text Selector" info: 'SENTENCE HERE' slug: "/components/text-selector" implementationOf: "Text Selector" navigation: "Components" topics: ["Components"] platform: "Design" technology: ["Design"] designSystemVersion: "1.0.0" communities: ["All"] related: [ ["Swatch Selector", "/components/swatch-selector"], ["Color", "/foundations/color"], ]

## Overview

The Text Selector is a group of tag-style, bordered labels, offering a single selection between several variants.

<img width="687" alt="image" src="https://user-images.githubusercontent.com/103776594/224791819-8da929ea-583a-4688-a2d4-73eee8359e68.png">

### See it in Figma

## Visual Considerations

The Text Selector has two sizes: standard and large. The standard size is typically used for desktop implementations or interfaces with dense information. The large size has a bigger hitspace for mobile devices and greater prominence if the content calls for it.

Individual Text Selectors can have a fixed width of 6rem, or they may hug contents with 12px (0.75rem) of left & right padding and 6px (0.375rem) of top & bottom padding.

Text Selectors should follow the [KDS color system style grid](https://design.kroger.com/foundations/style-grid), including `prominent`, `subtle` and `alternate` kinds. However, only `border` variants should be available for an unselected state, and `fill` variants for a selected state.

Text Selectors may be used in an inverse presentation when used on a sufficiently dark background.

## Content Considerations

## Interactive Considerations

## Accessibility Considerations

## Additional Functionality

## Platform Differences