### [Desktop] Notifications for Mods
So mods are alerted to an issue within their scope.
Possibly a bigger alert for reported illegal activity.

### Bot API
Provide an easy way to interface with an external bot via REST-ful or websocket api. A channel specific API key would be generated on creation, giving only moderators access to keep abuse down.  This key would allow posting with no rate limiting.

Potential use cases: IRC bot to relay to an IRC channel, Tox bot, custom website that doesn't like livechan's silly rate limiter and captcha.

### General API
To create mobile or desktop applications.

### Board Specific UserID
Apply unique salt per board to prevent cross-board profiling of users by channel owners.  Permit global mods to view unsalted ID/IP.