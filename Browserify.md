Task to bundle javascript files, find them, bring them all and in the darkness bind them.

### Use
```shell
$ gulp browserify
```

### Options
```javascript
var assets = '../Assets';
var options = {

  // ...

 js: {
	build: true,
	minify: true,
	bundles: [
		{
			name: 'App',
			src: './js/app.js' // Relative to gulpfile.js
		}
	],
	dest: assets + '/js',
	browserifyOptions: {
		noParse: [
			// require.resolve('jquery')
		]
	}
}

  // ...

};
module.exports = options;
```

Property | Type | Attachments | Description
:--------|:-----|:------------|:-----------
**build** | boolean | _required_ | Use browserify task or not.
**minify** | boolean | _required_ | Minify JS files in dest folder when `$ gulp stage` is used.
**bundles** | array | _required_ | Array of bundles to create.
**bundles->name** | string | _optional_ | Name of the bundle. Just used for console output.
**bundles->src** | string | _required, relative to gulpfile.js_ | Entry point script of the bundle.
**bundles->dest** | string | _optional, relative to gulpfile.js_ | Optional destination for this bundle.
**dest** | string | _required, relative to gulpfile.js | Destination for all bundles, unless specified on the bundle.
**browserifyOptions** | object | _optional_ | Additional options passed to the browserify module.