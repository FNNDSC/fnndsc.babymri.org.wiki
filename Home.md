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
            style: <SEE NEXT SECTION>,
            pages: <SEE NEXT SECTION>
        };
```

### Chapter style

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