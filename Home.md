Welcome to the fnndsc.babymri.org wiki!

## Getting started...

... understanding how the website is built...

All the logic to build the website can be found at: https://github.com/FNNDSC/fnndsc.babymri.org/blob/master/app/scripts/app.js

### Chapter

The website is divided in chapters.
Each chapter has defined property such as label, style and pages.

* **Label**: The text will appear in the website when we reference the chapter (in the toolbar for instance)
* **Style**: The color scheme we will be using (see next section)
* **Pages**: The pages which will be inside this chapter

```javascript
chapter1 = {id: 'welcome',
            label: 'Welcome',
            style: styleObj,
            pages: pagesObj
        };
```

### Chapter style

Style only defines the color scheme to be used in this chapter.
We use the Google Material Design approach to style our elements.

We define the "palette for our application as below.

* **Primary color**: is used for most of the elements in the interface.
* **Accent color**: is used to give some contrast on some elements if needed, such as a button.

For both primary and accent colors, we provide 3 variations of the color (light, normal and dark) and define a color for the font to display nicely on it.
(More information at: http://www.google.com/design/spec/style/color.html#color-ui-color-application)

Please note that there is also "wb" (wb stands for **W**hite background and **B**lack text) and "bw" variations in each palette. Those are convenience variations as we always want to have access to black and white for whatever reason. (it might change in the future)

```javascript
styleObj = {primary: {
              normal : {
                color: '#3F51B5',
                font: '#ffffff'},
              light : {
                color: '#C5CAE9',
                font: '#ffffff'},
              dark : {
                color: '#303F9F',
                font: '#ffffff'},
              bw : {
                color: '#212121',
                font: '#f9f9f9'},
              wb : {
                color: '#f9f9f9',
                font: '#212121'}
              },
            accent: {
              normal : {
                color: '#E91E63',
                font: '#ffffff'},
              light : {
                color: '#F8BBD0',
                font: '#000000'},
              dark : {
                color: '#C2185B',
                font: '#ffffff'},
              bw : {
                color: '#212121',
                font: '#f9f9f9'},
              wb : {
                color: '#f9f9f9',
                font: '#212121'}
              }
            };
```

### Chapter pages

chapter1 = {id: 'welcome',
            label: 'Welcome',
            style: {
              primary: {
                normal : {
                  color: '#3F51B5',
                  font: '#ffffff'},
                light : {
                  color: '#C5CAE9',
                  font: '#ffffff'},
                dark : {
                  color: '#303F9F',
                  font: '#ffffff'},
                bw : {
                  color: '#212121',
                  font: '#f9f9f9'},
                wb : {
                  color: '#f9f9f9',
                  font: '#212121'}
                },
              accent: {
                normal : {
                  color: '#E91E63',
                  font: '#ffffff'},
                light : {
                  color: '#F8BBD0',
                  font: '#000000'},
                dark : {
                  color: '#C2185B',
                  font: '#ffffff'},
                bw : {
                  color: '#212121',
                  font: '#f9f9f9'},
                wb : {
                  color: '#f9f9f9',
                  font: '#212121'}
                }
              },
            pages: [
              {id:'home',
              label: 'Home',
              element: 'home-element',
              key: '1ZIXvH4lmPGYzGkVxbfBvr-kc6dbIiqwbs95VcjqvzWY'
            },
            {id:'challenges',
              label: 'Challenges',
              element: 'home-element',
              key: '1UDJ_SgF744k_xK90iISx7Gxt_-luxD7W8bvVB-f6jW8'
            }
        };
```
### Sheets location

### Understanding the colors