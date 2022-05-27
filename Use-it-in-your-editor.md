## Contents

- [Visual Studio Code](#visual-studio-code)
  - [From the Shopify Liquid extension](#from-the-shopify-liquid-extension)
  - [From the Prettier extension](#from-the-prettier-extension)
- [Other editors](#other-editors)

## Visual Studio Code

You have two options:
- Use it from the [Shopify Liquid](https://marketplace.visualstudio.com/items?itemName=Shopify.theme-check-vscode) extension
- Use it with the [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) extension

### From the Shopify Liquid extension

The code formatter is baked into the extension. But since it is still in _dev preview_. It is opt-in.

1. [Install the Shopify Liquid VS Code extension](https://shopify.dev/themes/tools/theme-check/vscode).
2. In your `settings.json` configuration file (Command palette > `Preferences: Open Settings (JSON)`), add the following settings to turn on the feature.
    ```json
    {
      "shopifyLiquid.formatterDevPreview": true,
    }
    ```
   1. (Optional) If you'd like to turn on format-on-save, add the following:
      ```json
      {
        "shopifyLiquid.formatterDevPreview": true,
        "[liquid]": {
          "editor.defaultFormatter": "Shopify.theme-check-vscode",
          "editor.formatOnSave": true
        },
      }
      ```
3. From any Liquid file, you can `Format Document`:
   - Right click > `Format Document`
   - Command palette (`⌘+⇧+p`) > `Format Document`
   - Press a keyboard shortcut

### From the Prettier extension

1. Install `prettier` and the `@shopify/prettier-plugin-liquid` packages in your repo.

   ```bash
   yarn add -D prettier @shopify/prettier-plugin-liquid
   ```

   **Note:** because of the implementation details of this plugin, the installation **must be local** to the repository (cannot be a global install).

2. Install the [Prettier VS Code extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode).
3. From any Liquid file, you can `Format Document`:
   - Right click > `Format Document`
   - Command palette (`⌘+⇧+p`) > `Format Document`
   - Press a keyboard shortcut

## Other editors

TODO.
