The whole system operates using a simple JavaScript based configuration as below. Normally this file is named as **antwar.config.js**. The cli tool will pick that up.

```javascript
module.exports = {
  output: 'build', // where to output build, defaults to `build`
  siteName: 'Antwar', // The name of the site. Will be used for example in the page title.
  deploy: {
    branch: 'master', // defaults to gh-pages, see https://www.npmjs.com/package/gh-pages for more
  },
  theme: {
    name: 'antwar-default-theme', // which theme to load, matches to NPM name
    navigation: [ // navigation used by theme
      {title: 'Home', path: '/'},
      {title: 'Blog', path: '/blog'},
      {title: 'Getting started', path: '/getting-started'}
    ]
  }
};
```

Additional properties may be passed here and they should be available at site templates. We may want to consider prefixing (ie. `_output`) here to separate system variables from user ones.