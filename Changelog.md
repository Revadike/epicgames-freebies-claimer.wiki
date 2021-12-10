# Changelog

### V1.5.7
 * Fixed breaking bug that occured with new offer type: edition [#159](https://github.com/Revadike/epicgames-freebies-claimer/issues/159)
 * Merged Apprise image to main for docker [#157](https://github.com/Revadike/epicgames-freebies-claimer/issues/157)

### V1.5.6
 * Added optional Apprise notifications [#143](https://github.com/Revadike/epicgames-freebies-claimer/issues/143)
 * Improved update checking [#155](https://github.com/Revadike/epicgames-freebies-claimer/issues/155)
 * Improved docker integration

### V1.5.5
 * Fixed testing [#137](https://github.com/Revadike/epicgames-freebies-claimer/issues/137)
 * Fixed getting slug (for addons) ([#134](https://github.com/Revadike/epicgames-freebies-claimer/issues/134) [#135](https://github.com/Revadike/epicgames-freebies-claimer/issues/135) [#136](https://github.com/Revadike/epicgames-freebies-claimer/issues/136))

### V1.5.4
 * Create data directory to improve k8s convenience [#123](https://github.com/Revadike/epicgames-freebies-claimer/issues/123)
 * Added optional Pushbullet notifications, if `pushbulletApiKey` option is present in `config.json` [#131](https://github.com/Revadike/epicgames-freebies-claimer/issues/131)

### V1.5.3
 * Fixed missing history.json

### V1.5.2
 * Fixed a looping issue

### V1.5.1
 * Added docker support [#105](https://github.com/Revadike/epicgames-freebies-claimer/issues/105)
 * Fixed getting wrong offer ([#107](https://github.com/Revadike/epicgames-freebies-claimer/issues/107) [#108](https://github.com/Revadike/epicgames-freebies-claimer/issues/))
 * No longer logs in to check for new freebies [#109](https://github.com/Revadike/epicgames-freebies-claimer/issues/109)
 * Keep track of claimed freebies history [#110](https://github.com/Revadike/epicgames-freebies-claimer/issues/110)

### V1.5.0
 * Fixed login
 * Fixed purchase (claiming)
 * Removed ownership check (broken)
 * Removed unneeded dependencies
 * Code restyling

### V1.4.1
 * Removed the need for graphql query

### V1.4.0
 * Added two factor authentication (2fa) support while EpicGames changed policy ([#17](https://github.com/Revadike/epicgames-freebies-claimer/issues/17) [#19](https://github.com/Revadike/epicgames-freebies-claimer/issues/19) [#21](https://github.com/Revadike/epicgames-freebies-claimer/issues/21))
 * Added update checker [#20](https://github.com/Revadike/epicgames-freebies-claimer/issues/20)

### V1.3.0
 * Changed method of obtaining free games list [#13](https://github.com/Revadike/epicgames-freebies-claimer/issues/13)
 * Added better logger [#14](https://github.com/Revadike/epicgames-freebies-claimer/issues/14)

### V1.2.3
 * Small bugfix

### V1.2.2
 * Added looping feature a.k.a. run forever* [#2](https://github.com/Revadike/epicgames-freebies-claimer/issues/2)
 * Added multi-account support*

*Please update your config accordingly

### V1.2.1
 * Makes `rememberLastSession` optional in config or launch parameter [#8](https://github.com/Revadike/epicgames-freebies-claimer/issues/8)
 * Added ESLint linter

### V1.2.0
 * Now allows web login, if normal login fails, e.g. due to captcha [#3](https://github.com/Revadike/epicgames-freebies-claimer/issues/3)

*Please run `npm install` again, to install `epicgames-client-login-adapter`, required to utilize this new feature

### V1.1.2
 * Enables `rememberLastSession` by default* [#4](https://github.com/Revadike/epicgames-freebies-claimer/issues/4)

*Please run `npm update` to update `epicgames-client`, required to utilize this new feature

### V1.1.1
 * Ensured all search results for all namespaces are purchased

### V1.1.0
 * Added support for email/password arguments
 * Moved saved credentials to config.json
 * Ensured all search results are returned
 * Fixed program not exiting

### V1.0.0
 * Initial release
