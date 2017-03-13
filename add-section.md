Create a directory that contains the section.

    cd src/
    mkdir fancy-element/

Create base element into this directory

    cd fancy-element/
    vim fancy-element.html

``` html

<link rel="import" href="../../bower_components/polymer/polymer.html">
<link rel="import" href="../common-element/section-behavior.html">

<dom-module id="fancy-element">
  <template>
    <style>
      :host {
        --app-primary-color: #4285f4;
        --app-secondary-color: black;

        display: block;
      }
    </style>


    Hello fancy-element.

  </template>

  <script>
    Polymer({
      is: 'fancy-element',
      behaviors: [SectionBehavior],
      properties: {
        section: {
          type: String,
          value: 'fancy',
        },
      },
    });
  </script>
</dom-module>

```

Update the of `fnndsc-app.html`.

    cd src/
    vim fnndsc-app.html

``` html

<!-- Add submenu-->
<paper-submenu>
    <paper-icon-item class="menu-trigger">
    <iron-icon icon="icons:star" item-icon></iron-icon>
    FANCY
    </paper-icon-item>
    <paper-menu class="menu-content">
    <a data-route="fancy/overview" href$="{{prefixUrl}}/fancy/overview" on-tap="_scrollTop">
        <paper-item>Overview</paper-item>
    </a>
    </paper-menu>
</paper-submenu>

<!-- Add element in iron-pages-->
<fancy-element name="fancy" current-section="[[page]]" route="[[subroute]]"></fancy-element>
```

Add the section in the `polymer.json` fragments to make sure the build works.

    cd fnndsc.babymri.org/
    vim polymer.json

``` json

{
  "entrypoint": "index.html",
  "shell": "src/fnndsc-app.html",
  "fragments": [
    ...,
    "src/fancy-element/fancy-element.html"
  ],

```