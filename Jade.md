Convert Jade files to HTML. 

### Options
```javascript
var assets = '../Assets';
var options = {

  // ...

  jade: {
    src: 'jade/**/*.jade',
    views: 'jade/views/**/*.jade',
    dest: '../Styleguide',
    minify: false,
    build: true,
    locals: {}
  }

  // ...

};
module.exports = options;
```

Property | Type | Attachments | Description
:--------|:-----|:------------|:-----------
**src** | string | _required, relative to gulpfile.js_ | Tells the watcher where your jade files are stored.
**views** | string | _required, relative to gulpfile.js_ | There are the jade files you want to convert to HTML. Do not store partials or layout files in this directory.
**dest** | string | _required, relative to gulpfile.js_ | Where gulp will save the HTML files.
**minify** | boolean | _optional_ | Whether or not to minify the HTML files. Your backender may be happy if you choose not to.
**build** | boolean | _required_ | Wheter you want to use the jade build task or not.
**locals** | object | _optional_ | Object passed to the jade compiler, any vars you want to use in your jade files go there.