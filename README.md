# Bludit Handbook

A minimal VS Code snippet extension for [Bludit](https://www.bludit.com/) plugin and theme development.

Open this folder in VS Code and press **F5** to launch an Extension Development Host. In a PHP file, type a prefix inside a PHP block and select the snippet:

| Prefix | Purpose |
| --- | --- |
| `bludit-plugin` | Basic plugin class with a sidebar hook |
| `bludit-hook` | Render a theme plugin hook |
| `bludit-content` | Loop over theme pages |

Use Tab to move between snippet placeholders. The plugin snippet is a starting point for `plugin.php`; Bludit plugins and themes also need their own metadata and other files. See the [Bludit documentation](https://docs.bludit.com/) for details.
