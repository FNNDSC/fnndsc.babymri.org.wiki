Welcome to the fnndsc.babymri.org wiki!

## Getting started...

... understanding how the website is built...

All the logic to build the website can be found at: https://github.com/FNNDSC/fnndsc.babymri.org/blob/master/app/scripts/app.js

We take care of the navigation bars,responsivness, etc. You just worry about the content!

### Chapter

The website is divided in chapters.
Each chapter has defined property such as label, style and pages.

* **Label**: The text will appear in the website when we reference the chapter (in the toolbar for instance)
* **Style**: The color scheme we will be using in this chapter (see next section)
* **Pages**: The pages which will be inside this chapter (see next section)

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

That but most important piece are the pages. A page object is composed of:

* **Label**: The text will appear in the website when we reference the chapter (in the toolbar for instance)
* **Element**: Which template element will be used for this page
* **Key**: key which is the location of the related google spreadsheet

So far we have 3 different template elements. Home element is the base element. Members and contact elements are based on the home element and allow use to display more things such a member cards and maps.

* **home-element**: http://fnndsc.github.io/fnndsc.babymri.org/#nirs/introduction
* **members-element**: http://fnndsc.github.io/fnndsc.babymri.org/#mri/members
* **contact-element**: http://fnndsc.github.io/fnndsc.babymri.org/#meg/contact

```javascript
pageObj = [{id:'home',
            label: 'Home',
            element: 'home-element',
            key: '1ZIXvH4lmPGYzGkVxbfBvr-kc6dbIiqwbs95VcjqvzWY'
           },
           {id:'challenges',
            label: 'Challenges',
            element: 'home-element',
            key: '1UDJ_SgF744k_xK90iISx7Gxt_-luxD7W8bvVB-f6jW8'
           }
        ];
```
### Sheets location

All the spreadsheets are stored on google drive:
https://drive.google.com/drive/u/1/folders/0B8u7h0aKnydhZm1qcGY3eW42UmM

The naming convention of a spreadsheet is chapterId-pageId.

For instance, the spreadsheet which is used to fill the "Home" page in the "Welcome" chapter is welcome-home.

### Editing Home-Element Sheet

**First row should always contains the following entries: type, text, image, class, palettebg, colorbg, palettefont, colorfont.**

Next rows should contain the following:
* **type**: text | image | text_image : this entry is text only, image only or text and an image.
* **text**: text to be displayed. Leave empty if image only.
* **image**: url of image to be displayed. Leave empty if text only.
* **class**: change the default appearance. See possible [values](https://docs.google.com/a/babymri.org/spreadsheets/d/1PKjWVTxDCcZMZ-u_olb70yWPMCRWtMb2pv2JXO8FCYE/edit#gid=0) and [result](http://nicolasrannou.github.io/webapp-core/components/webapp-core/demo.html#demo/home)
* **palettebg**: primary | accent : palette to be used for the background color.
* **colorbg**: light | normal | dark | bw | wb : variation to be used for the background color.
* **palettefont**: primary | accent : palette to be used for the font color.
* **colorfont**: light | normal | dark | bw | wb : variation to be used for the font color.

`
**Pro tip**: Add an empty "text" row with "text_spacer" class at the end of the spreadsheet to ensure it resizes properly.
`

`
**Pro tip2**: Add an empty "text" row between elements if you want more spacing.
`

Live example: http://nicolasrannou.github.io/webapp-core/components/webapp-core/demo.html#demo/home

### Editing Members-Element Sheet

**First row should always contains additional entries from Home-Element: firstname, middlename, lastname, title, more, department, hospital, phoneoffice, phonecell, locationstreet, locationcity, picture**

Those new entries are used only if the new type **member** is specified.

* **type**: text | image | text_image | **member**

**member** type creates a card element for this row. If the user clicks on the card, it goes to full screen mode.

Live example: http://nicolasrannou.github.io/webapp-core/components/webapp-core/demo.html#mri/members

### Edit Contact-Element Sheet

**First row should always contains additional entries from Home-Element: latitude, longitude**

Those new entries are used only if the new type **location** is specified.

* **type**: text | image | text_image | **location** | **person**

**location** creates a google map with the webpage, center on latitude and longitude coordinates.

**person** creates a contact section with provided member information (name, position, phone number, etc.)

Live example: http://fnndsc.github.io/fnndsc.babymri.org/#meg/contact