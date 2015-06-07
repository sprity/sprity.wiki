# Variables in custom templates

* **layouts** - an array of layout objects &lt;*Array*&gt;
  * **name** - name of the layout &lt;*Sring*&gt;
  * **classname** - classname of layout &lt;*Sring*&gt;
  * **layout** - object with the layout data
    * **height** - height of the layout &lt;*Number*&gt;
    * **width** - width of the layout &lt;*Number*&gt;
    * **items** - array of objects with information about the tiles &lt;*Array*&gt;
      * **height** - height of the tile &lt;*Number*&gt;
      * **width** - width of the tile &lt;*Number*&gt;
      * **baseWidth** - width of the smallest dimension of the tile &lt;*Number*&gt;
      * **baseHeight** - height of the smallest dimension of the tile &lt;*Number*&gt;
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
    * **baseWidth** - width of the smallest dimension of the sprite &lt;*Number*&gt;
    * **baseHeight** - height of the smallest dimension of the sprite &lt;*Number*&gt;

Example template:

```handlebars
{{#each layouts}}
  {{#each sprites}}

    {{#if dpi}}
    @media (-webkit-min-device-pixel-ratio: {{ratio}}), (min-resolution: {{dpi}}dpi) {
    {{/if}}
    .testClass {
      background-image: url('{{escimage url}}');
      {{#if dpi}}
      background-size: {{width}} {{height}};
      {{/if}}
    }
    {{#if dpi}}
    }
    {{/if}}
  {{/each}}

  {{#each layout.items}}
  .{{../classname}}-{{meta.name}} {
    background-position: {{x}} {{y}};
    width: {{width}}px;
    height: {{height}}px;
  }
  {{/each}}
{{/each}}

```
