## Browser plugins for Chrome, Firefox and Edge

Here are some free browser plugins that I use to test webpages.

### Automated checking

My recommendation here is to try more than one of these when testing a webpage, because they all use different accessibility engines so may pick up things that others don't.

Also, you shouldn't rely solely on these automated tools to test for accessibility issues. There are limitations to these tools and the results will often need checking to ensure they are correct.

You should combine automated testing with manual testing to get the best results.

- [WebAim WAVE extension](http://wave.webaim.org/extension/)
- [ARC Toolkit](https://www.tpgi.com/arc-platform/arc-toolkit/)
- [axe DevTools](https://www.deque.com/axe/browser-extensions/)
- [Accessibility Insights](https://accessibilityinsights.io/)

(A note on using [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) -  If you are using Chrome, then you have access to Lighthouse which is an automated tool to help you improve the quality of web pages, which includes scoring a page for accessibility. It uses the [axe-core](https://github.com/dequelabs/axe-core) accessibility engine but only runs a subset of the [accessibility rules](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md), whereas axe DevTools runs all the rules, so you might as well just use that extension)

### Other useful plugins

- [Silktide Accessibility Checker](https://silktide.com/toolbar/)
- [WCAG Color Contrast Checker](https://accessibleweb.com/color-contrast-checker/)
- HeadingsMap
  - [HeadingsMap for Chrome](https://chromewebstore.google.com/detail/headingsmap/flbjommegcjonpdmenkdiocclhjacmbi)
  - [HeadingsMap for Firefox](https://addons.mozilla.org/en-US/firefox/addon/headingsmap/)
  - [HeadingsMap for Edge](https://microsoftedge.microsoft.com/addons/detail/headingsmap/bokekiiaddinealohkmhjcgfanndmcgo)
- Toggle JavaScript
  - [Toggle JavaScript for Chrome](https://chromewebstore.google.com/detail/toggle-javascript/cidlcjdalomndpeagkjpnefhljffbnlo)
  - [JavaScript Toggle On and Off for Firefox](https://addons.mozilla.org/en-GB/firefox/addon/javascript-toggler/)
  - [JavaScript Toggle On and Off for Edge](https://microsoftedge.microsoft.com/addons/detail/javascript-toggle-on-and-/ihjhpikpfleehggnjhhlogahjdnpkpdb)

---

## Bookmarklets

Here are some bookmarklets that I use when testing for accessibility.

- [Validate this page](https://validator.w3.org/favelets.html)  
Submits the URL to the W3 validator to check for HTML errors

- [WCAG parsing only](https://www.tpgi.com/wcag-2-0-parsing-error-bookmarklet/)  
Used in conjunction with the 'Validate this page' above, this bookmarklet then parses the results from the validator to roughly show any [WCAG 2.1 4.1.1 Parsing](https://www.w3.org/WAI/WCAG21/Understanding/parsing.html) errors. Although this criterion has been removed in WCAG 2.2, it can be useful to show any errors that might affect accessibility.

- [Text spacing](https://codepen.io/stevef/full/YLMqbo)  
Quick test of [WCAG 1.4.12 Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) by increasing line height, paragraph spacing, letter spacing and word spacing

- [Target size](https://cdpn.io/pen/debug/YzdwWZw)  
Checks [WCAG 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) by showing any overlapping controls

The [Department for Education accessibility and inclusive design manual bookmarklets](https://accessibility.education.gov.uk/knowledge-hub/tools-testing/bookmarklets) section is worth looking at.

The [Department for Environment, Food and Rural Affairs (Defra) accessibility resources](https://defra-design.github.io/accessibility/resources/content/accessibility-testing-bookmarklets/) website have a good list of bookmarklets and tools. This is useful for those on managed laptops where you may not have permission to install additional tools.

There is also a list of [bookmarklets by Adrian Roselli](https://adrianroselli.com/2015/01/css-bookmarklets-for-testing-and-fixing.html) that you may steal.

---

## Assistive technology (AT) and accessibility settings

This is a list of assistive technologies that I use when testing for accessibility.

There is more information in GOV.UK's service manual on [testing with assistive technologies](https://www.gov.uk/service-manual/technology/testing-with-assistive-technologies) which lists the different combinations of assistive technologies and browsers that government services must work with to meet their [Service Standard](https://www.gov.uk/service-manual/service-standard).

- [JAWS](https://www.freedomscientific.com/Products/software/JAWS/) (Windows screen reader)
- [NVDA](https://www.nvaccess.org/) (Windows screen reader)
- [VoiceOver for iOS](https://support.apple.com/en-gb/guide/iphone/iph3e2e415f/ios) (Apple mobile screen reader)
- [VoiceOver for Mac](https://support.apple.com/en-gb/guide/voiceover/welcome/mac) (Apple desktop screen reader
- [TalkBack - part of Android](https://support.google.com/accessibility/android/answer/6283677) (Mobile screen reader)
- [Dragon](https://www.nuance.com/en-gb/dragon.html) (Speech recognition software)
- [ZoomText](https://www.freedomscientific.com/products/software/zoomtext/) (Screen magnification software)

There are also other accessibility settings that can be activated as part of the operating system of your device that can be used for testing, such as:
- [Windows Magnifier](https://support.microsoft.com/en-gb/windows/use-magnifier-to-make-things-on-the-screen-easier-to-see-414948ba-8b1c-d3bd-8615-0e5e32204198)
- [Windows Narrator](https://support.microsoft.com/en-gb/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1)
- [Apple Zoom on iOS](https://support.apple.com/en-gb/guide/iphone/iph3e2e367e/ios)
- [Apple Zoom on iPadOS](https://support.apple.com/en-gb/guide/ipad/ipad9a245e3e/ipados)
- [Apple Zoom on Mac](https://support.apple.com/en-gb/guide/mac-help/mh40579/mac)
- [Apple Voice Control on mobile devices](https://support.apple.com/en-gb/111778)
- [Apple Voice Control on Mac](https://support.apple.com/en-gb/102225)

---

## Online tools

- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)  
Enter foreground and background colours to check contrast ratios

- [Estimate how many people using your website might be disabled](https://how-many.herokuapp.com/)  
Tool that estimates the number of people with disabilities who use a website

---

## Automation

- [Axe-core](https://github.com/dequelabs/axe-core)
- [Pa11y](http://pa11y.org/)

---

## Overlays / widgets

You may come across accessibility overlays or widgets that aim to improve the accessibility of your website. Some claim to make your site compliant with accessibility regulations. They work by applying extra code, usually JavaScript and CSS, to attempt to make improvements to the front-end code.

It has not been proven that any overlay can cause a website to be completely compliant with the regulations.

Therefore, the general advice is not to use them.

Some have been known to make a website worse from an accessibility point of view and many accessibility experts will not recommend their usage.

- [Accessibility guidance for development - NHS digital service manual](https://service-manual.nhs.uk/accessibility/development)
- [Overlay Fact Sheet](https://overlayfactsheet.com/en/)
- [Accessibility overlays don’t guarantee compliance with European legislation](https://www.edf-feph.org/accessibility-overlays-dont-guarantee-compliance-with-european-legislation/)
- [FTC orders AI accessibility startup accessiBe to pay $1M for misleading advertising](https://techcrunch.com/2025/01/03/ftc-orders-ai-accessibility-startup-accessibe-to-pay-1m-for-misleading-advertising/)