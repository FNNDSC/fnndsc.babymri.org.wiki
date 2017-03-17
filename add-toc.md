**Study case:** Add a table of content in the "Overview" page of the "X-ray" section.

**Duration:** 15mn.

**Author:** Nicolas Rannou.

### 1. Add the TOC behavior to `xray-overview.html`.

Adding a behavior to an element gives it super powers. Adding `TOCBehavior` to the `xray-overview` element allows it to setup a proper table of content in the page.

Import the `TOC` behavior in `xray-overview.html`, by adding `<link rel="import" href="../common-element/toc-behavior.html">` at the top of the page, **AFTER** `<link rel="import" href="../../bower_components/polymer/polymer.html">`.

```html

<link rel="import" href="../../bower_components/polymer/polymer.html">
...
<link rel="import" href="../common-element/toc-behavior.html">
...
<dom-module id="xray-overview">
...

```

Add the `TOC` behavior to the element definition:

```javascript

Polymer({
    is: 'xray-overview',
    behaviors: [TOCBehavior],
});

```

### 2. Add markup.

Make sure the `href` and `label` of the `li` match the `id` of the element we want to scroll to on click.

```html

<nav>
    <div>Contents</div>
    <ul>
        <li><a href="#wwd" label="wwd" on-tap="__scrollTo">What we do</a></li>
    </ul>
</nav>

...

<h3 id="wwd">What we do</h3>

```