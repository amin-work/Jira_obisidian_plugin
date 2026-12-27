# Jira Issue Manager for Obsidian, customized build

This is a patched build of [Alamion's Jira Issue Manager 1.12.0](https://github.com/Alamion/obsidian-jira-sync/releases/tag/1.12.0). The upstream project is distributed under the MIT license. See [LICENSE](LICENSE).

This build gives the marked note body priority over a duplicate description property, adds a desktop command to upload vault images and PDFs, and supports placing uploaded images in Jira REST API v2 descriptions that use the Wiki Style Renderer.

## Install

1. Place `main.js`, `manifest.json`, and `styles.css` in your vault's `.obsidian/plugins/jira-sync/` directory.
2. Reload Obsidian and enable Jira Issue Manager. Configure your Jira connection inside Obsidian.
3. For attachments, open a Jira issue note, link or embed vault files, and run **Upload note attachments to Jira**. After selecting an image embedded in the Description section, **Upload and show inline** also updates the Jira description.

## Add files and inline images to a work log

In Obsidian desktop, open a Jira issue note and run **Update work log in Jira manually**. Enter the time you spent and write your work log message. Click **Add files** to select images and PDFs.

For a connection that uses Jira REST API v2, place the cursor in the message and click **Insert inline** beside an image. On **Submit**, the plugin uploads the files to the Jira issue and replaces the placeholder with an inline image. Jira must render wiki images in the Work Log view. Other selected files appear as download links in the message.

## Comments and work logs in new notes

Copy [Jira Issue.md](templates/Jira%20Issue.md) into your vault and select it under **Jira Issue Manager → General settings → Template path**. The template includes the built-in comments section. For work logs, add a mapping under **Field mappings** with the field name `worklogs` and Jira field tag `worklog`. Leave **To Jira** blank and use this **From Jira** expression:

```js
(issue.fields.worklog?.worklogs ?? [])
  .map(log => `- ${log.started?.slice(0, 10) ?? ""} · ${log.author?.displayName ?? "Unknown"} · ${log.timeSpent ?? ""}`)
  .join("\n") || "No Jira work logs yet"
```

The plugin fills these sections with the entries Jira returns when importing an issue or refreshing its note.
