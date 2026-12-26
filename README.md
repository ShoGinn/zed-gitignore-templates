# Gitignore Templates for Zed

Insert project and global `.gitignore` templates from [github/gitignore](https://github.com/github/gitignore). The templates are bundled for offline use.

## Install and use

1. In Zed, install [Git Firefly](https://github.com/zed-extensions/git_firefly) for syntax highlighting and the **Git Ignore** language. If your setup already uses the **Gitignore** language, it can use the same snippets.
2. Install **Gitignore Templates** from Zed's Extensions gallery. To try a checkout, run `zed: install dev extension` in the command palette and select the checkout.
3. Open a `.gitignore`, type `Python`, `Node`, or `macOS`, and accept the `.gitignore` snippet from the completion list. You can insert multiple templates into one file.

For a personal ignore file with a different name, select **Git Ignore** or **Gitignore** from Zed's language picker. Inserting a template only changes the open file.

Zed [matches snippet filenames to lowercase language names](https://zed.dev/docs/extensions/snippets). The extension keeps `snippets/gitignore.json` for the original **Gitignore** scope and adds `snippets/git ignore.json` for Git Firefly's **Git Ignore** scope. Both contain the same catalog. Use a Zed build that [supports multiple snippet files per extension](https://github.com/zed-industries/zed/pull/45829).

Zed [checks for published extension updates at startup](https://zed.dev/docs/reference/all-settings#auto-update-extensions), unless the installed version is pinned. For a dev checkout, pull changes and run `zed: rebuild dev extension`. If that command is unavailable, reinstall the dev extension.

## Refresh the templates

The bundled catalog uses the root and `Global/` templates from [github/gitignore at `2dd7806`](https://github.com/github/gitignore/tree/2dd7806f98e9d52e8568c52afe126c0721f38dcf). To refresh, check out the desired revision of that repository and run:

```sh
python3 scripts/refresh.py /path/to/gitignore
```

The command regenerates both snippet files together from the supplied checkout. Review the generated changes and update the source revision in this README.

The macOS template uses Git's `[[:cntrl:]]` class for two filenames that contain a carriage return. Zed converts a literal carriage return into a line break when saving. The class also matches other control characters at those positions.

## Credits

- Mahmud Ridwan ([hjr265](https://github.com/hjr265)) created this extension. Scott Ginn ([ShoGinn](https://github.com/ShoGinn)) contributed the Git Ignore scope fix, expanded catalog, and refresh script.
- [github/gitignore](https://github.com/github/gitignore) provides the templates under [CC0 1.0](https://github.com/github/gitignore/blob/main/LICENSE).
- [Git Firefly](https://github.com/zed-extensions/git_firefly) provides Git syntax highlighting in Zed.
