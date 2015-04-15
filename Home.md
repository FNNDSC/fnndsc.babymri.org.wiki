Welcome to the fnndsc.babymri.org wiki!

In this page, we will tell you all you need to know to edit the google spreadsheet.

## Getting started...

### Understanding how the website is built

The pages which compose the website are defined there: https://github.com/FNNDSC/fnndsc.babymri.org/blob/master/app/scripts/app.js

The website is divided in chapters.
Each chapter has defined property such as a name, a color scheme and pages.

```javascript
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