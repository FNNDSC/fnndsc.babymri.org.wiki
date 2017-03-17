**Study case:** Add a "Overview" page in the "X-ray" section to the website.

**Duration:** 25mn.

**Author:** Nicolas Rannou.

### 1. Beef up the `xray-element.html` from [the section page](https://github.com/FNNDSC/fnndsc.babymri.org/wiki/add-section).

    cd xray-element/
    vim xray-element.html

`xray-element.html` should contain the following code.

``` html

<link rel="import" href="../../bower_components/polymer/polymer.html">

<link rel="import" href="../../bower_components/app-route/app-route.html">
<link rel="import" href="../../bower_components/iron-pages/iron-pages.html">
<link rel="import" href="../../bower_components/iron-selector/iron-selector.html">

<link rel="import" href="../common-element/section-behavior.html">

<dom-module id="xray-element">
  <template>
    <style>
      :host {
        --app-primary-color: #4285f4;
        --app-secondary-color: black;

        display: block;
      }

      iron-pages {
        padding: 48px 62px;
      }
    </style>

    <app-route
        route="[[route]]"
        pattern="/:page"
        data="{{routeData}}",
        tail="{{subroute}}">
    </app-route>

    <app-route
        route="[[subroute]]"
        pattern="/:uid"
        data="{{subrouteData}}">
    </app-route>

    <iron-pages fullbleed
            selected="[[page]]"
            attr-for-selected="name"
            fallback-selection="error404"
            role="main">
            <xray-overview name="overview"></xray-overview>
            <xray-error404 name="error404"></xray-error404>
        </iron-pages>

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

Notice that we now have a `xray-overview` and a `xray-error404` pages listed.
```
    <iron-pages fullbleed
            selected="[[page]]"
            attr-for-selected="name"
            fallback-selection="error404"
            role="main">
            <xray-overview name="overview"></xray-overview>
            <xray-error404 name="error404"></xray-error404>
        </iron-pages>
```

`xray-overview` is the new page we will be creating.

`xray-error404` is a fallback page that you may have to create if not there yet. The user gets redirected to this page if something goes wrong during routing and should not worry about it as long that is exists.

### 2. Add `xray-error404` page if it doesn't exist

    cd xray-element/
    vim xray-error404.html

``` html

<link rel="import" href="../../bower_components/polymer/polymer.html">

<dom-module id="xray-error404">
  <template>
    <style>
      :host {
        display: block;

        padding: 10px 20px;
      }
    </style>
    Oops you hit a XRay 404. <a href="/">Head back to home.</a>
  </template>

  <script>
    Polymer({
      is: 'xray-error404',
    });
  </script>
</dom-module>

```

### 2. Add `xray-overview` page

    cd xray-element/
    vim xray-overview.html

`xray-overview` should contain the following:

``` html

<link rel="import" href="../../bower_components/polymer/polymer.html">

<link rel="import" href="../common-element/footer-element.html">
<link rel="import" href="../common-element/common-styles.html">

<dom-module id="xray-overview">
  <template>
    <style include="common-styles"></style>
    <style>
      :host {
        display: block;
      }
    </style>

    <article class="flow">
      <header class="center">
        <h1 class="maxflow centerText">Welcome to the XRay Overview</h1>
        <h2 class="maxflow ">@ FNNDSC</h2>
      </header>

      <main>

        <section class="center">

          <div class="imageContainer maxflow">
            <div>
              <img src="/images/art/22_cropped.png">
            </div>
            <div>
              <h3>Who we are</h3>
              <p>We are the etal Neonatal Neuroimaging and Developmental Science Center (FNNDSC) from Boston Children's Hospital.</p>
              <p>We bring together a multidisciplinary team of researchers from the fields of medicine, engineering, computer science, and neuroscience.</p>
            </div>
          </div>

        </section>

        <section class="center primary">
          <div class="imageContainer maxflow">
            <div>
              <img src="/images/art/mri_T1_SAG.jpg">
            </div>
            <div>
              <h3>What we do</h3>
              <p>We push the boundaries of research in Magnetic Resonance Imaging (MRI), Magnetoencephalography (MEG), and Near-infrared Spectroscopy (NIRS).</p>
              <p>We develop new technologies that can lead to improvements in healthcare for infants and children.</p>
            </div>
          </div>
        </section>

        <section class="center primaryInverted">
          <h3 class="maxflow centerText">Join a study!</h3>
        </section>

      </main>

      <footer-element></footer-element>

    </article>

  </template>

  <script>
    Polymer({
      is: 'xray-overview',
    });
  </script>
</dom-module>

```

There is quite a bit going on there to give you a quick idea of the markup while editing the code.

Note that `<dom-module id="xray-overview">` and `is: 'xray-overview',` both refer to `xray-overview`

### 4. Reference the `xray-overview` in the left navigation drawer

We already did that while creating the "X-Ray" section [here](https://github.com/FNNDSC/fnndsc.babymri.org/wiki/add-section#add-a-submenu).
### 5. Add the pages in the `polymer.json` fragments to make sure the build works.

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
    "src/xray-element/xray-element.html",
    "src/xray-element/xray-overview.html",
    "src/xray-element/xray-error404.html"
  ],

```