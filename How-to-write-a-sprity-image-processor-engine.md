# How to write a sprity image processor engine

sprity image processor engines are simple node modules. They have to expose two methods.

```javascript
module.exports = {
  create: function (tiles, opt) {
  },
  scale: function (base, opt) {
  }
}
```

## The create method

The create method is used to generate the base sprite. The base sprite is the sprite with the biggest dimensions. All other sprites are created from the base sprite. The create method take two arguments.

* **tiles** - array of all tiles in the sprite &lt;*Array*&gt;
  * **height** - height of the tile &lt;*Number*&gt;
  * **width** - width of the tile &lt;*Number*&gt;
  * **x** - X position of the tile within the sprite &lt;*Number*&gt;
  * **y** - Y position of the tile within the sprite &lt;*Number*&gt;
  * **type** - the image type (e.g png) &lt;*String*&gt;
  * **offset** - offset (the margin option from sprity) used when positioning the sprite &lt;*Number*&gt;
  * **contents** - Buffer of the tile contents &lt;*Buffer*&gt;
  * **path** - path to the tile file &lt;*String*&gt;
* **options** - options used for the sprite creation
  * **width** - width of the sprite &lt;*Number*&gt;
  * **height** - height of the sprite &lt;*Number*&gt;
  * **bgColor** - background color of the sprite e.g. [255, 255, 255, 0] &lt;*Array*&gt;
  * **log** - the log object if the processor needs to write out informations
    * **log** - normal log level function e.g. options.log.log(message) &lt;*Function*&gt;
    * **warn** - warn log level function e.g. options.log.warn(message) &lt;*Function*&gt;
    * **debug** - debug log level function e.g. options.log.debug(message) &lt;*Function*&gt;
    * **error**  - error log level function e.g. options.log.error(message) &lt;*Function*&gt;
    * **success** - success log level function e.g. options.log.success(message) &lt;*Function*&gt;
  * **options** - raw options object given to sprity by the user (e.g. command line options) &lt;*Object*&gt;

The create method must return a [bluebird](https://www.npmjs.com/package/bluebird) promise (Other promise libraries may also work). The promise has to be fullfilled with an object with the following properties:

* **type** - type of the sprite (e.g. png) &lt;*String*&gt;
* **mimeType** - mime type of the sprite (e.g. image/png) &lt;*String*&gt;
* **contents** - contents of the sprite &lt;*Buffer*&gt;
* **width** - width of the sprite &lt;*Number*&gt;
* **height** - height of the sprite &lt;*Number*&gt;

Example:

```javascript
function create (tiles, options) {
  return new Promise(function (resolve, reject) {
    // iterateOverTiles function should add tiles to an empty canvas and then return the image
    // the implementation of the iterateOverTiles function would be where you need to invoke the image library that you want to use
    iterateOverTiles()
      .then(function (sprite) {
        resolve({
          type: sprite.type,
          mimeType: 'image/' + sprite.type,
          contents: sprite.buffer,
          width: sprite.width,
          height: sprite.height
        });
    });
  });
}
```

## The scale method

The scale method is called when there is more then one dimension. It is used to scale down the base image to the other required dimensions. The scale method takes two arguments.

* **baseSprite** - the base sprite created by the create method
  * **name** - name of the sprite &lt;*String*&gt;
  * **url** - css path to the sprite &lt;*String*&gt;
  * **type** - type of the sprite (e.g. png) &lt;*String*&gt;
  * **contents** - contents of the sprite &lt;*Buffer*&gt;
  * **dpi** - dpi value &lt;*Number*&gt;
  * **ratio** - scaling ratio of the sprite &lt;*Number*&gt;
  * **width** - width of the sprite &lt;*Number*&gt;
  * **height** - height of the sprite &lt;*Number*&gt;
* **options** - options used for the scaling of the base sprite
  * **scale** - scale factor for the scaled down sprite &lt;*Number*&gt;
  * **width** - width of the scaled down sprite &lt;*Number*&gt;
  * **height** - height of the scaled down sprite &lt;*Number*&gt;
  * **log** - the log object if the processor needs to write out informations
    * **log** - normal log level function e.g. options.log.log(message) &lt;*Function*&gt;
    * **warn** - warn log level function e.g. options.log.warn(message) &lt;*Function*&gt;
    * **debug** - debug log level function e.g. options.log.debug(message) &lt;*Function*&gt;
    * **error**  - error log level function e.g. options.log.error(message) &lt;*Function*&gt;
    * **success** - success log level function e.g. options.log.success(message) &lt;*Function*&gt;
  * **options** - raw options object given to sprity by the user (e.g. command line options) &lt;*Object*&gt;

The scale method must return a [bluebird](https://www.npmjs.com/package/bluebird) promise (Other promise libraries may also work). The promise has to be fullfilled with an object with the following properties:

* **type** - type of the sprite (e.g. png) &lt;*String*&gt;
* **mimeType** - mime type of the sprite (e.g. image/png) &lt;*String*&gt;
* **contents** - contents of the sprite &lt;*Buffer*&gt;
* **width** - width of the sprite &lt;*Number*&gt;
* **height** - height of the sprite &lt;*Number*&gt;

Example:

```javascript
function scale (base, options) {
  return new Promise(function (resolve, reject) {
    // scaleImage function use the image library of your choice to scale down the image.
    // either use options.scale or options.width and options.height to scale the image
    scaleImage(base, options.scale)
      .then(function (scaledSprite) {
        resolve({
          type: scaledSprite.type,
          mimeType: 'image/' + scaledSprite.type,
          contents: scaledSprite.buffer,
          width: scaledSprite.width,
          height: scaledSprite.height
        });
    });
  });
}
```

## More examples

Have a look at the already existing image processors:

* [sprity-lwip](https://github.com/sprity/sprity-lwip/blob/master/index.js)
* [sprity-canvas](https://github.com/sprity/sprity-canvas/blob/master/index.js)
* [sprity-gm](https://github.com/sprity/sprity-gm/blob/master/index.js)

## Publishing image processor engines

If you want to make your image processor public just publish it to npm as every other npm module. Please add `sprity` to the keywords in your `package.json`. The keyword is a must have if you want to be able to install the package via [sprity-cli](https://www.npmjs.com/package/sprity-cli).

Example:

```json
{
  ...
  "keywords": [
    "sprites",
    "sprite",
    "canvas",
    "sprity"
  ],
  ...
}
```

## On more thing

Please let me know when you published a image processor. So I can update the list of image processors in the sprity documentation.
