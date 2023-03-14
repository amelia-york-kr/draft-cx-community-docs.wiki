title: "Variant Selector Text" info: 'Variant Selector Tag provides a text-based single selection between multiple options.' slug: "/components/variant-selector-text" implementationOf: "Variant Selector Text" navigation: "Components" topics: ["Components"] platform: "Design" technology: ["Design"] designSystemVersion: "1.0.0" communities: ["All"] related: [ ["Variant Selector Swatch", "/components/variant-selector-swatch"], ["Color", "/foundations/color"], ]

## Overview

The Variant Selector - Text is a group of tag-style, bordered labels, offering a single selection between several variants.

<img width="687" alt="image" src="https://user-images.githubusercontent.com/103776594/224791819-8da929ea-583a-4688-a2d4-73eee8359e68.png">

### See it in Figma

* [CX - Web](https://www.figma.com/file/gLZ4t6KJ4HZeyDHEJTjNZ5/CX---Web?node-id=166%3A4580&t=WVNw1Kl2hH1OkkDM-4)
* [CX - Android](https://www.figma.com/file/qLagAZ1A0JeO07ZIVF7d5f/CX---Android?node-id=744%3A7764&t=IkG3xluk1tqQthgz-4)
* [CX - iOS](https://www.figma.com/file/d7whp6VLQQSVo1h9WYCQkW/CX---iOS?node-id=916%3A6131&t=fxnZP621e9aVFTE2-4)

## Visual Considerations

The Text Selector has two sizes: standard and large. The standard size is typically used for desktop implementations or interfaces with dense information. The large size has a bigger hitspace for mobile devices and greater prominence if the content calls for it.

Individual Text Selectors can have a fixed width of 6rem, or they may hug contents with the following dimensions:

* Standard: 
  * Left & Right Padding: 12px (0.75rem) 
  * Top & Bottom Padding: 6px (0.375rem)

* Large: 
  * Left & Right Padding: 12px (0.75rem) 
  * Top & Bottom Padding: 12px (0.75rem)

When displayed in a group, there should be 8px (0.5rem) of spacing between each selector.

Text Selectors should follow the [KDS color system style grid](https://design.kroger.com/foundations/style-grid), including `prominent`, `subtle` and `alternate` kinds. However, only `border` variants should be available for an unselected state, and `fill` variants for a selected state. The palette can be customized.

Text Selectors may be used in an inverse presentation when used on a sufficiently dark background.

## Content Considerations

The Text Selector should only contain text. This text does not truncate, with the container increasing in width for the standard variant and wrapping to additional lines within the fixed width variant. The user may also use a line break to push text to a second line.

The group label is optional. When the label is enabled, the selection text appears after the label's colon. For example, if the label is "**Color:**" and the user selects Blue, the label appears as "**Color:** Blue"

## Interactive Considerations

This component has the following interaction states:

* Default (Border)
* Selected (Fill)
* Unavailable (40% opacity, strikethrough)
* Selected unavailable (40% opacity, strikethrough, 2px/0.125rem border)

Only one option can be selected at a time.

Users can still select unavailable variants. When selected, unavailable variants show a thicker border and display a callout inline message that says "This selection is unavailable. Please choose another option." This is the default error, but the user may provide custom error text. The Add to Cart button is also replaced with "Item Unavailable" when an unavailable variant is selected.

![image](https://user-images.githubusercontent.com/103776594/225039177-c00b85f5-72d2-4702-a244-c1c5c825faf8.png)

## Accessibility Considerations

When selecting or focusing on an unavailable variant, screen readers should include "Option unavailable" in the accessibility label.

### Relevant WCAG Success Criterion

* [1.1.1: Non-text Content](https://www.w3.org/WAI/WCAG21/quickref/#non-text-content)
* [2.1.1: Keyboard](https://www.w3.org/WAI/WCAG21/quickref/#keyboard)
* [2.4.6: Focus Visible](https://www.w3.org/WAI/WCAG21/quickref/#focus-visible)
* [3.3.2 Labels or Instructions](https://www.w3.org/WAI/WCAG21/quickref/#labels-or-instructions)
* [4.1.2: Name, Role, Value](https://www.w3.org/WAI/WCAG21/quickref/#name-role-value)

## Additional Functionality

## Platform Differences

On native and mobile web, the user should have the option to change the Text Selectors to horizontal scroll (default behavior), or to wrap to more than one line. Scrolling Text Selectors will most commonly be used on product pages, while stacked selectors are used for search and filtering.

On web, the user has the option to truncate longer lists of options to four, with additional selectors hidden behind a tertiary "See more" button. The text of this button can be set by the user.

![image](https://user-images.githubusercontent.com/103776594/225107786-8a0842f6-5eaa-4c3d-b76b-10c83b101030.png)

The button changes to "See less" when expanded.

![image](https://user-images.githubusercontent.com/103776594/225107917-96b40377-80a3-489f-9544-782333bdf5ed.png)