### Usage
Compile the fonts with:
```
$ gulp iconfont
```
To compile the font, place a SVG icon in the specified folder. Name the file carefully, you will be using the filename to reference that icon later (e.g. home.svg). The compiler will rename your svg file and add an ascii code, but you don't have to bother.

In your **HTML** you can insert an icon with:
```HTML
<a href="/">
  <i class="gfx gfx-home"></i>
  <span>Home sweet home</span>
</a>
```

In your **LESS** files you can use the mixin as follows. All needed styles will be applied to the element:
```LESS
.icon {
  .gfx(home);
}
```

If you want to use the :after pseudo element instead of the :before to display the icon, you can add a second class/parameter:
```HTML
<a href="/">
  <span class="gfx gfx-home after">Home sweet home</span>
</a>
```
```LESS
.other-icon {
  .gfx(home, after);
}
```

### Options
```javascript
var assets = '../Assets';
var options = {

  // ...

  iconfont: {
    src: 'svg/**/*.svg',
    dest: assets + 'fonts',
    name: 'fonticons',
    class: 'gfx',
    template: 'gulp/utils/iconfont-template.less',
    lessDest: 'less/modules/scaffolding/',
    rootPath: '/tcseti2015/media/Assets/fonts/'
  }

  // ...

};
module.exports = options;
```

Property | Type | Attachments | Description
:--------|:-----|:------------|:-----------
**src** | string | _required, relative to gulpfile.js_ | Tells the watcher where your svg files are stored.
**dest** | string | _required, relative to gulpfile.js_ | Where gulp will save the TTF, EOT, WOFF and SVG files.
**name** | string | _required_ | The name of the font (name.ttf).
**class** | string | _optional_ | Define the class attribute you want to use for icons. This assigns basic styling like `font-family: name;` to that element.
**template** | string | _required, relative to gulpfile.js_ | Path to the template based on which the less file will be generated.
**lessDest** | string | _required, relative to gulpfile.js_ | Path to your less source. The generated less file will be stored there.
**rootPaht** | string | _required, relative to webroot | Where the browser will be looking for the font files.

### Dependencies
- [gulp](https://github.com/gulpjs/gulp)
- [gulp-iconfont](https://github.com/nfroidure/gulp-iconfont)
- [gulp-consolidate](https://github.com/timrwood/gulp-consolidate)
- [gulp-rename](https://github.com/hparra/gulp-rename)
- utils/handleErrors
- options