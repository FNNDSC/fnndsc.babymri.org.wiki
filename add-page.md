```diff
-You can extend the app by adding more views that will be demand-loaded
-e.g. based on the route, or to progressively render non-critical sections of the
-application. Each new demand-loaded fragment should be added to the list of
-`fragments` in the included `polymer.json` file. This will ensure those
-components and their dependencies are added to the list of pre-cached components
-and will be included in the `bundled` build.
```

Beef up the `fancy-element.html` from [the section page](https://github.com/FNNDSC/fnndsc.babymri.org/wiki/add-section).

    cd fancy-element/
    vim fancy-element.html

``` html

<link rel="import" href="../../bower_components/polymer/polymer.html">

<link rel="import" href="../../bower_components/app-route/app-route.html">
<link rel="import" href="../../bower_components/iron-pages/iron-pages.html">
<link rel="import" href="../../bower_components/iron-selector/iron-selector.html">

<link rel="import" href="../common-element/section-behavior.html">

<dom-module id="fancy-element">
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
            <mri-overview name="overview"></mri-overview>
            <mri-error404 name="error404"></mri-error404>
        </iron-pages>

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

Add `fancy-overview.html` page.

    cd fancy-element/
    vim fancy-overview.html

``` html

<link rel="import" href="../../bower_components/polymer/polymer.html">

<link rel="import" href="../common-element/common-styles.html">

<dom-module id="fancy-overview">
  <template>
    <style include="common-styles"></style>
    <style>
      :host {
        display: block;
      }
    </style>

    <article class="flow">
      <header class="center">
        <h1 class="maxflow centerText">Welcome to the DEV Team</h1>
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

      <footer class="center">
        <h4 class="maxflow">Copyright</h4>
        <p class="maxflow">FNNDSC 2017</p>
      </footer>
    </article>

  </template>

  <script>
    Polymer({
      is: 'fancy-overview',
    });
  </script>
</dom-module>

```

Add a `fancy-error404.html` page.

    cd fancy-element/
    vim fancy-error404.html

``` html

<link rel="import" href="../../bower_components/polymer/polymer.html">

<dom-module id="fancy-error404">
  <template>
    <style>
      :host {
        display: block;

        padding: 10px 20px;
      }
    </style>
    Oops you hit a Fancy 404. <a href="/">Head back to home.</a>
  </template>

  <script>
    Polymer({
      is: 'fancy-error404',
    });
  </script>
</dom-module>

```

Add the pages in the `polymer.json` fragments to make sure the build works.

    cd fnndsc.babymri.org
    vim polymer.json

``` json

{
  "entrypoint": "index.html",
  "shell": "src/fnndsc-app.html",
  "fragments": [
    ...,
    "src/fancy-element/fancy-element.html",
    "src/fancy-element/fancy-overview.html",
    "src/fancy-element/fancy-error404.html"
  ],

```