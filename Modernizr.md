## Step 1: Install required modules
Don't forget the save and exact flag
```bash
yarn add modernizr modernizr-loader -SE
```

## Step 2: Add to `webpackConfig` in config/values.js:
You need to import appRootDir and path at the top of file.
```js
// Make sure you have this 👇
// import appRootDir from 'app-root-dir';
// import path from 'path';

webpackConfig(webpackConfig, buildOptions) {
  const { target, mode } = buildOptions;

  // Modernizer
  // @see https://modernizr.com/docs
  // @see https://github.com/peerigon/modernizr-loader

  // Add this line 👇
  webpackConfig.resolve.alias.modernizr$ = path.resolve(appRootDir.get(), './.modernizrrc');

  // Add this block 👇
  if (target === 'client') {
    webpackConfig.module.rules.push({
      test: /\.modernizrrc.js$/,
      loader: 'modernizr-loader',
    }, {
      test: /\.modernizrrc(\.json)?$/,
      loader: 'modernizr-loader!json-loader',
    });
  }
}
```

## Step 3: Create the file ".modernizrrc" in the root folder
Add the features you want into the **feature-detects** list.
```json
{
  "minify": true,
  "options": [],
  "feature-detects": [
    "elem/picture",
    "..."
  ]
}
```

## Step 4: Use it!
```js
import Modernizr from 'modernizr';

Modernizr.on('flash', hasFlash => !hasFlash && alert('No flash awesomeness for you...'));
```