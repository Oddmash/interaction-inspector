# Chrome Web Store preparation

This is a candidate listing, not proof of a published item. Verify publisher access, actual listing status, version and store review in the [Developer Dashboard](https://chrome.google.com/webstore/devconsole) before publication.

## Listing draft

- Name: Interaction Inspector
- Category: Developer Tools (verify current dashboard category)
- Short description: Inspect DOM events, keyboard focus, and element state on the active tab.
- Icon: `public/icon-128.png`
- Screenshot: `store-demo-1280x800.png` from the verified Chromium CI captures, using the synthetic demo and production toolbar action.
- Support: https://github.com/Oddmash/interaction-inspector/issues
- Privacy notice: https://github.com/Oddmash/interaction-inspector/blob/main/docs/privacy.md (verify publicly accessible after merge).

### Description

Interaction Inspector helps frontend developers understand what happens between a user action and a UI change. Click the extension's toolbar icon, pick an element, and inspect its state while reproducing an interaction.

- Inspect focus, focus-visible, tabindex category and selected ARIA state.
- Record the latest 200 trusted interaction events and filter the timeline.
- Copy normalized inspection evidence as Markdown for a bug report.

The tool runs only when activated in the current tab. It does not store or transmit inspected data, collect telemetry, or record input values, passwords, keyboard keys, or page text.

## Privacy and permission disclosures

Single purpose: inspect interaction behavior on the active tab for development and accessibility debugging. Explain `activeTab` as temporary user-activated access and `scripting` as injection of the local inspector. Describe the local in-memory processing and user-initiated clipboard export accurately in the dashboard; do not assert legal or policy compliance solely from this document. See [privacy notice](privacy.md).

## Submission checklist

- [ ] Confirm publisher identity, registration, existing item and current published version.
- [ ] Download the package artifact from a successful CI run for the approved main revision, verify its checksum and inspect the ZIP root.
- [ ] Inspect and upload the current icon and real 1280 × 800 screenshot; publish only accurate listing claims.
- [ ] Verify privacy URL and complete all required data-handling and permission disclosures.
- [ ] Submit for Chrome Web Store review after the maintainer confirms the required account and policy fields.
- [ ] Verify the published listing URL and version; install from the store in a clean profile and exercise the toolbar, element picking, recording and reset. Update repository metadata only after verified publication.

Current official guidance: [publish](https://developer.chrome.com/docs/webstore/publish), [listing images](https://developer.chrome.com/docs/webstore/images), [listing requirements](https://developer.chrome.com/docs/webstore/program-policies/listing-requirements).
