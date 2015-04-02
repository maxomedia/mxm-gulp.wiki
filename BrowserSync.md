This tasks starts the browserSync server. Use it to test your page on localhost.

### Usage
```shell
$ gulp browsersync
```

### Options
```javascript
var assets = '../Assets';
var options = {

  // ...

  browserSync: {
      active: true,
      server: {
          baseDir: 'test/html'
      }
  }

  // ...

};
module.exports = options; 
```

Property | Type | Attachments | Description
:--------|:-----|:------------|:-----------
**active** | boolean | _required_ | Wether you want to use browsersync or not.
**server** | object | _required_ | Options for the browsersync node module.
**baseDir** | string | _required_ | Server root path.