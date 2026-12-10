# Changelog

## 0.4.0

- New `forever` keyword: a snooze keeps reminding until you answer, with no end time and no reminder limit. Example: `/snooze Renew my passport at 9am every 24h forever`. It cannot be combined with `until`. The agent's `snooze_create` tool accepts `forever` too.

## 0.3.4

- Works with Hermes 1.0: `requires_hermes` no longer has an upper bound.
