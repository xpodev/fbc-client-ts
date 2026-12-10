# Changelog

## 0.2.0

- Attachments: `sendFeedback`, `requestSupport`, `captureException` and
  `captureMessage` take `attachments` (browser `File`s, or bytes or text with a file
  name), uploaded once the item is sent. New `uploadAttachment(target, id, file)` to
  attach a file to an item already sent. Needs a key with the `attachments` capability.
- `sendFeedback` and `requestSupport` now resolve with `{ id, attachments,
  failedAttachments }` (still including `id`).
- New `uploadTimeoutMs` option (default 2 minutes).

## 0.1.0

First release.

- `FeedbackClient` with `sendFeedback`, `requestSupport`, `captureException`,
  `captureMessage`, `addBreadcrumb`, `track`, `getKeyInfo`, `installGlobalHandlers`
- Browsers and Node 18+, no dependencies, ESM with TypeScript types
- In browsers, reports carry the current page URL and queued analytics are sent
  when the page is hidden
