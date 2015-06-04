_This Wiki page is out of date and covers the SystemJS 0.16 branch only. For the latest documentation see https://github.com/systemjs/systemjs/tree/master/docs._

An optional syntax for version support can be used: `moduleName@version`.

For example, consider an app which wants to specify the jQuery version through config:

```javascript
  System.versions['jquery'] = '2.0.3';
```

Now an import of the form:

```javascript
  System.import('jquery');
```

will load `/lib/jquery@2.0.3.js`.

This centralises the version management to the configuration file, which is key to handling versions with correct caching.

For multi-version support, provide an array of versions:

```javascript
  System.versions['jquery'] = ['2.0.3', '1.8.3'];
```

These correspond to `/lib/jquery@2.0.3.js` and `/lib/jquery@1.8.3.js`.

Semver-compatible requires of any of the following forms can be used:

```javascript
  System.import('jquery')        // -> /lib/jquery@2.0.3.js
  System.import('jquery@2')      // -> /lib/jquery@2.0.3.js
  System.import('jquery@2.0')    // -> /lib/jquery@2.0.3.js
  
  System.import('jquery@1')      // -> /lib/jquery@1.8.3.js
  System.import('jquery@1.8')    // -> /lib/jquery@1.8.3.js
  System.import('jquery@1.8.2')  // -> /lib/jquery@1.8.2.js
  
  // semver compatible form (caret operator ^)
  System.import('jquery@^2')     // -> /lib/jquery@2.0.3.js
  System.import('jquery@^1.8.2') // -> /lib/jquery@1.8.3.js
  System.import('jquery@^1.8')   // -> /lib/jquery@1.8.3.js
```