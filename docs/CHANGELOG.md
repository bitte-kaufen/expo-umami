# Changelog

## [Unreleased]

### Added
- `identifyUser(userId)` and `clearUser()` for logged-in user tracking via Umami distinct IDs

### Changed
- Event queue now stores typed batch items (`event` and `identify`) for Umami's `/api/batch` API

### Fixed
- Persisted events from earlier versions are converted to the new storage format on load. Malformed entries are dropped
- `identifyUser` does nothing when the client is disabled, as `trackEvent` does

## [0.3.0] - 2026-12-14

### Added
- `disabled` config option to skip all event queueing and network requests (useful for development builds)
- With `debug: true`, a disabled client logs the events it skips

## [0.2.6] - 2025-12-13

### Changed
- Android User-Agent now uses an app-specific format (`<AppName>/<version> (Linux; Android ...) Expo/<version>`) instead of a Chrome browser string, to improve how Umami detects Android app traffic

## [0.2.5] - 2025-12-12

### Changed
- Screen dimensions are rounded to whole pixels (e.g. `393x852` instead of fractional values)

## [0.2.4] - 2025-12-07

### Changed
- **Breaking:** `trackEvent` and the other tracking functions take a URL and use it as-is; the automatic screen name formatting (kebab-casing, removing `Screen`) is gone. The only normalization left is adding a leading `/`
- **Breaking:** the event name option was renamed from `name` to `eventName`

### Added
- `title` option to set the event title (defaults to the URL)

### Removed
- `change-case` dependency

## [0.2.3] - 2025-12-07

No user-facing changes (test setup only).

## [0.2.2] - 2025-12-07

### Fixed
- Batch requests now use the format Umami's `/api/batch` endpoint expects (`{ type: 'event', payload }` per event)
- The generated User-Agent is now sent with batch requests

## [0.2.1] - 2025-12-07

### Fixed
- Config plugin can now be used from `app.json`: added the `app.plugin.js` entry point and fixed the plugin's exports

## [0.2.0] - 2025-12-07

### Added
- `app` entry in `package.json` pointing to the config plugin build

## [0.1.0] - 2025-12-07

### Added
- Initial release of @bitte-kaufen/expo-umami
- Easy configuration via `app.json` config plugin or programmatic initialization
- Automatic event batching using Umami's `/api/batch` endpoint
- Smart queue flushing on app background/inactive state
- Optional AsyncStorage persistence for offline event support
- Event name support for custom events (clicks, impressions, etc.)
- Convenience methods: `trackClick()`, `trackImpression()`, `trackCustomEvent()`
- Automatic user agent generation for iOS and Android
- Automatic screen name formatting and URL generation
- TypeScript support with full type definitions
- Debug logging mode
- Manual flush capability
- Queue size monitoring

### Features
- **Batching**: Configurable batch size (default: 10 events) and interval (default: 30s)
- **Offline Support**: Events persist across app restarts when enabled
- **App State Management**: Auto-flush when app backgrounds
- **Custom Events**: Support for event names to track clicks, impressions, and custom interactions
- **Flexible API**: Choose between pageviews and custom events based on your needs

### API
- `initUmami(config?)` - Initialize client
- `trackEvent(screenName, options?)` - Track events/pageviews
- `trackScreenView(screenName, options?)` - Alias for trackEvent
- `trackClick(elementName, options?)` - Track click events
- `trackImpression(elementName, options?)` - Track impression events
- `trackCustomEvent(screenName, eventName, options?)` - Track custom named events
- `flush()` - Manually flush queue
- `isInitialized()` - Check initialization status
- `getQueueSize()` - Get current queue size
