# Changelog

## 0.4.1

- `requires_hermes` stops below Hermes 2.0.0: Snooze is checked on Hermes 1.0, and a future major release gets a clear "not compatible" message instead of a broken reminder.

## 0.4.0

- New `forever` keyword: a snooze keeps reminding until you answer, with no end time and no reminder limit. Example: `/snooze Renew my passport at 9am every 24h forever`. It cannot be combined with `until`. The agent's `snooze_create` tool accepts `forever` too.

## 0.3.4

- Works with Hermes 1.0: `requires_hermes` no longer has an upper bound.
