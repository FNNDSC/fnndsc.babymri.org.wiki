Add the TOC behavior to `fancy-overview.html`.

```html

<link rel="import" href="../common-element/toc-behavior.html">

...

Polymer({
    is: 'fancy-overview',
    behaviors: [TOCBehavior],
});

```

Add some markup. Make sure the `href` and `label` of the `li` match the `id` of the element we want to scroll to on click.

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