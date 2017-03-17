

**Study case:** Add a new "X-ray" section to the website.

**Duration:** 15mn.

**Author:** Nicolas Rannou.


### 1. Create a directory that will contain the section.

    cd src/
    mkdir xray-element/

### 2. Create a base element in this directory

    cd xray-element/
    vim xray-element.html

The element should contain the following code:

``` html

<link rel="import" href="../../bower_components/polymer/polymer.html">
<link rel="import" href="../common-element/section-behavior.html">

<dom-module id="xray-element">
  <template>
    <style>
      :host {
        --app-primary-color: #4285f4;
        --app-secondary-color: black;

        display: block;
      }
    </style>


    Hello xray-element.

  </template>

  <script>
    Polymer({
      is: 'xray-element',
      behaviors: [SectionBehavior],
      properties: {
        section: {
          type: String,
          value: 'xray',
        },
      },
    });
  </script>
</dom-module>

```

Notice the `<dom-module id="xray-element">`, `is: 'xray-element',` and `value: 'xray',` that must all reference `xray`.

### 3.Update the content of `fnndsc-app.html`.

    cd src/
    vim fnndsc-app.html

``` html

<!-- Add submenu-->
<paper-submenu>
    <paper-icon-item class="menu-trigger">
    <iron-icon icon="icons:star" item-icon></iron-icon>
    X-ray
    </paper-icon-item>
    <paper-menu class="menu-content">
    <a data-route="fancy/overview" href$="{{prefixUrl}}/fancy/overview" on-tap="_scrollTop">
        <paper-item>Overview</paper-item>
    </a>
    </paper-menu>
</paper-submenu>

<!-- Add element in iron-pages-->
<xray-element name="xray" current-section="[[page]]" route="[[subroute]]"></xray-element>
```

### 4. Add the section in the `polymer.json` fragments to make sure the build works.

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