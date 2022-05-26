This package exposes a `standalone.js` that can be used alongside Prettier's own `standalone.js` to make the Liquid plugin work in browsers without a compile step.

## With a npm CDN

First, grab both standalone scripts from an npm CDN like [unpkg](https://unpkg.com/):

```html
<script src="https://unpkg.com/prettier/standalone.js"></script>
<script src="https://unpkg.com/@shopify/prettier-plugin-liquid/standalone.js"></script>
```

Then use Prettier with Liquid, just like this:

```js
prettier.format(YOUR_CODE, {
  plugins: [prettierPluginLiquid],
  parser: 'liquid-html',
});
```