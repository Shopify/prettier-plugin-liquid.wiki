You can use prettier in the terminal as you would normally with Node.js.

## As a local dependency

You can add prettier as a script in your `package.json`,

```json
{
  "scripts": {
    "prettier": "prettier"
  }
}
```

and then run it via

```bash
yarn run prettier path/to/file.liquid --write
# or
npm run prettier -- path/to/file.liquid --write
```

## As a global dependency

If you installed the plugin globally, run

```bash
prettier path/to/file.liquid --write
```