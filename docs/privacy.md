# Interaction Inspector privacy notice

Interaction Inspector helps developers inspect interaction events, focus and selected ARIA state in the active browser tab.

## Data processed on the current page

The extension activates when you click its toolbar action. It processes normalized event types, allowed element tags, focus state, selected ARIA tokens and tabindex categories in memory. It retains at most 200 events. It does not record keyboard keys or codes, input values, password data, page text, element IDs or classes, or free-form ARIA values. Editable-control keydowns and password targets are excluded.

Sessions clear when you navigate, close the inspector or reset it. The extension does not persist data, send network requests, collect telemetry or share inspected information with Oddmash or other third parties. Copy Markdown is an explicit user action that places the visible, normalized inspection summary on your clipboard; the extension does not transmit the copied content.

## Browser permissions

- `activeTab`: enables temporary access to the selected tab after you invoke the extension.
- `scripting`: injects the inspector into the active page after invocation.

There is no persistent host permission, storage, background recording or cross-site collection. The inspector covers the top-level document only.

## Contact

For questions about the extension's behavior or privacy, use the [Interaction Inspector issue tracker](https://github.com/Oddmash/interaction-inspector/issues). Do not include credentials, real page contents, or personal data in public issues.
