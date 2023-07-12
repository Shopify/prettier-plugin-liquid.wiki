You can use prettier in the terminal as you would normally with Node.js.

## As a local dependency

You can add prettier as a script in your `package.json`,

```json
{
  "scripts": {
    "format": "prettier --plugin=@shopify/prettier-plugin-liquid --write '**/*.liquid'"
  }
}
```

And then format all your Liquid files like this:

```bash
# npm way
npm run format

# yarn way
yarn format
```

## As a global dependency

If you installed the plugin globally, run

```bash
prettier --plugin=@shopify/prettier-plugin-liquid path/to/file.liquid --write
```