# BetterCaptchaAPI
BetterCaptchaAPI can be used to make some checks easily.
## `com.alonsoaliaga.bettercaptcha.api.BetterCaptchaAPI`
### Available methods
### `boolean hasPendingCaptcha(Player player)`
+ Returns whether or not the player is in captcha verification process.
### `boolean hasPendingCaptcha(UUID uuid)`
+ Returns whether or not the player with that uuid is in captcha verification process.
### `boolean startCaptcha(Player player)`
+ Attempts to start a captcha verification process for player. Returns whether success or not.
### `boolean stopCaptcha(Player player)`
+ Attempts to stop a captcha verification process for player. Returns whether success or not.
### `boolean isCached(Player player)`
+ Returns whether or not the player is cached. (Means if the player can join again without requiring captcha)
### `boolean isCached(UUID uuid)`
+ Returns whether or not the player uuid is cached. (Means if the player with that uuid can join again without requiring captcha)
### `ModeType getModeType()` (🔰 Since v0.4-BETA)
+ Returns the mode type of the server. FIRST_JOIN, NORMAL or NONE.

### Available events
### `StartCaptchaEvent`
+ When player starts captcha process. (On join or using /bettercaptcha start)
### `CompleteCaptchaEvent`
+ When player completes one captcha step. (If step is greater equal than max steps, then process ended)
### `FailCaptchaEvent`
+ When player fails one captcha step.