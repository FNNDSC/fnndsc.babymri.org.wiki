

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

You should add the following snippets in the file:

#### Add a submenu

You need to add a `submenu` that refers to the `xray` element in order for a new entry to appear in the left navigation drawer.

``` html

<!-- Add submenu-->
<paper-submenu>
    <paper-icon-item class="menu-trigger">
    <iron-icon icon="icons:star" item-icon></iron-icon>
    X-ray
    </paper-icon-item>
    <paper-menu class="menu-content">
    <a data-route="xray/overview" href$="{{prefixUrl}}/xray/overview" on-tap="_scrollTop">
        <paper-item>Overview</paper-item>
    </a>
    </paper-menu>
</paper-submenu>

```

Notice that:

- `X-ray` is the label that will appear in the left drawer.
- "icons:star" is the icon that will appear in the drawer before the label. All available icons are listed [here](https://www.webcomponents.org/element/PolymerElements/iron-icons/demo/demo/index.html).
- We added a link for the "Overview" page of the `xray` section. See [here](https://github.com/FNNDSC/fnndsc.babymri.org/wiki/add-page) for more information on adding a page to a section.

```
    <a data-route="xray/overview" href$="{{prefixUrl}}/xray/overview" on-tap="_scrollTop">
        <paper-item>Overview</paper-item>
    </a>
```

#### Add the `xray` base element page

``` html

<!-- Add element in iron-pages-->
<xray-element name="xray" current-section="[[page]]" route="[[subroute]]"></xray-element>
```

`xray-element` refers to the base element we created previously and `name="xray"` is required for more advanced functionnalities (url routing).

### 4. Add the section in the `polymer.json` fragments to make sure the build works.

Before deploying the website, we "build" it in order to minimize and optimize the code.

Building requires all pages to be listed in the `polymer.json` configuration file.

    cd fnndsc.babymri.org/
    vim polymer.json

``` json

{
  "entrypoint": "index.html",
  "shell": "src/fnndsc-app.html",
  "fragments": [
    ...,
    "src/xray-element/fancy-element.html"
  ],

```