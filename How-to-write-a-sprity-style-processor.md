# How to write a sprity style processor

sprity style processors are simple node modules. They have to expose three methods.

```javascript
module.exports = {
  process: function (layouts, opt, Handlebars) {
  },
  isBeautifyable: function (opt) {
  },
  extension: function (opt) {
  }
}
```

## The process method

The process method is called to create the styles. This is where the template and the layout data gets put together. The process method take three arguments.

* **layouts** - an array of layout objects &lt;*Array*&gt;
  * **name** - name of the layout &lt;*Sring*&gt;
  * **classname** - classname of layout &lt;*Sring*&gt;
  * **layout** - object with the layout data
    * **height** - height of the layout &lt;*Number*&gt;
    * **width** - width of the layout &lt;*Number*&gt;
    * **baseWidth** - width of the smallest dimension of the tile &lt;*Number*&gt;
    * **baseHeight** - height of the smallest dimension of the tile &lt;*Number*&gt;
    * **items** - array of objects with information about the tiles &lt;*Array*&gt;
      * **height** - height of the tile &lt;*Number*&gt;
      * **width** - width of the tile &lt;*Number*&gt;
      * **meta** - object of meta information of the tile
        * **base** - base path of the tile image &lt;*String*&gt;
        * **contents** - contents of the tile image &lt;*Buffer*&gt;
        * **fileName** - file name of the tile image &lt;*String*&gt;
        * **height:** - height of the tile image &lt;*Number*&gt;
        * **name:** - name of the tile image &lt;*String*&gt;
        * **path:** - local path to the tile image &lt;*String*&gt;
        * **type:** - type of the tile image (e.g png) &lt;*String*&gt;
        * **width:** - width of the tile image &lt;*Number*&gt;
      * **x** - X position of the tile &lt;*Number*&gt;
      * **y** - Y position of the tile &lt;*Number*&gt;
  * **sprites** - array of the available sprite images &lt;*Array*&gt;
    * **name** - name of the sprite &lt;*String*&gt;
    * **url** - css path to the sprite &lt;*String*&gt;
    * **type** - type of the sprite (e.g. png) &lt;*String*&gt;
    * **contents** - contents of the sprite &lt;*Buffer*&gt;
    * **dpi** - dpi value &lt;*Number*&gt;
    * **ratio** - scaling ratio of the sprite &lt;*Number*&gt;
    * **width** - width of the sprite &lt;*Number*&gt;
    * **height** - height of the sprite &lt;*Number*&gt;
* **options**  - raw options object given to sprity by the user (e.g. command line options) &lt;*Object*&gt;
* **Handlebars** - Handlebars instance with some registered Handlbars helpers needed for escaping strings

The process method must return a [bluebird](https://www.npmjs.com/package/bluebird) promise (Other promise libraries may also work). The promise has to be fullfilled with the source code of the style file.

Example:

```javascript
function process (layouts, opt, Handlebars) {
  return new Promise(function (resolve, reject) {
    // transformTemplate function should create the style file
    transformTemplate(function (source) {
      resolve(source);
    });
  });
}
```

### Additional Handlebars helpers available in process method

If you are using the sprity Handlebars instance the following helpers are available.

* **cssesc** - escapes css classnames
* **escimage** - escapes image urls so they are valid for use in css

Feel free to use what ever template engine you want to use. But keep in mind that you need to handle the appropriate css escaping.

## The isBeautifyable method

The method has to return whether the source code beautification is supported by [prettydiff](https://www.npmjs.com/package/prettydiff) or not. For example with sass it would return `false` but scss syntax would return `true`.

Example:

```javascript
function isBeautifyable (opt) {
  if (opt['style-type'] && opt['style-type'] === 'sass') {
    return false;
  }
  return true;
}
```

## The extension method

The extension method must return the file extension of the style. For example sass syntax would return `sass`, scss syntax return `scss`.

Example:

```javascript
function extension (opt) {
  return opt['style-type'] ? opt['style-type'] : 'scss';
}
```

## More examples

Have a look at the already existing style processors:

* [sprity-css](https://github.com/sprity/sprity-css/blob/master/index.js)
* [sprity-sass](https://github.com/sprity/sprity-sass/blob/master/index.js)
* [sprity-less](https://github.com/sprity/sprity-less/blob/master/index.js)

## Publishing style processors

If you want to make your style processor public just publish it to npm as every other npm module. Please add `sprity` to the keywords in your `package.json`. The keyword is a must have if you want to be able to install the package via [sprity-cli](https://www.npmjs.com/package/sprity-cli).

Example:

```json
{
  ...
  "keywords": [
    "css",
    "sass",
    "scss",
    "sprity"
  ],
  ...
}
```

## On more thing

Please let me know when you published a style processor. So I can update the list of style processors in the sprity documentation.
