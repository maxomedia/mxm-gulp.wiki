This task compiles less files into CSS (not minified), creates a sourcemap and applies prefixes. For the sake of performance, minification has been outsourced to the stage task.

### Usage
```shell
$ gulp less
```

### Options
```javascript
var assets = '../Assets';
var options = {

  // ...

  less: {
    src: 'less/**/*.less',
    main: 'less/main.less',
    dest: assets + '/css',
    suffix: '.min',
    autoprefix: [
      'Android >= 2.3',
      'Chrome >= 20',
      'Firefox >= 24', // Firefox 24 is the latest ESR
      'Explorer >= 8',
      'iOS >= 6',
      'Opera >= 12',
      'Safari >= 6'
    ],
    sourceMapRoot: '/webroot/Assets/css/'
  }

  // ...

};
module.exports = options;
```
Property | Type | Attachments | Description
:--------|:-----|:------------|:-----------
**src** | string | _required, relative to gulpfile.js_ | Tells the watcher where your less files are stored. If you do not specify a main file, this path will also serve as compilation source.
**main** | string | _optional, relative to gulpfile.js_ | When specified, will serve as compilation source, make sure you @import all your less files.
**dest** | string | _required, relative to gulpfile.js_ | Where gulp will save the CSS file and the sourcemap file.
**suffix** | string | _optional_ | Used by the task **stage** to suffix the minified CSS file. If you do not specify this option, the unminified CSS will be overwritten and minified.
**autoprefix** | array | _optional_ | This array is used by the [less-plugin-autoprefix](https://github.com/less/less-plugin-autoprefix) to define which prefixes to apply. Please visit [this list](https://github.com/ai/browserslist) to see available options.
**sourceMapRoot** | string | _required, relative to webroot_ | Where the sourcemap will be available for the browser.