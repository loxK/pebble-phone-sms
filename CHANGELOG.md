# Changelog

## 1.1.0 (2026-12-28)

- Calls placed from the watch can start on the phone speaker. The option is off by default: turn on "Start calls on speaker" in the settings of [Pebble Phone Connect 1.1.0](https://github.com/loxK/pebble-phone-sms-android/releases/latest).
- The call stays off the speaker when a headset is connected or while the watch is in Quiet Time.

## 1.0.2 (2026-12-09)

- The watchapp follows the permission system of the Pebble app 2.0 and declares none. After the update the Pebble app asks once to let Phone & SMS talk to Pebble Phone Connect; the watch shows nothing from the phone until that is allowed.
- Debug builds of the companion are no longer named in the published watchapp.

## 1.0.1 (2026-10-27)

- Works with Pebble Phone Connect under its final app ID, `io.github.loxk.pebblephone`. A copy of the companion installed before this release must be uninstalled and replaced with the current one.

## 1.0.0 (2026-10-27)

First release, for the Android companion Pebble Phone Connect 1.0.0.

- Favorites as cards with the contact photo, the next and previous ones loaded ahead
- Contacts by initial or by voice, by name or nickname, recent calls marked missed, incoming, outgoing or declined, and a full keypad usable by touch
- Call screen modeled on the system one, with photo, timer, mute, audio route and hang up
- Messages displayed like system notifications, browsed by buttons or touch, with Select opening the reply menu
- Quick launch opens directly on the call in progress
- Conversations with unread ones marked, and full messages, SMS and RCS alike, pictures included
- Background refresh of conversations and messages, keeping the current selection
- The latest missed call or text under the app name in the launcher, with its age
- Replies by dictation, by emoji or with quick replies written on the phone, and the conversation opened on the phone from the same menu
- Alphanumeric senders cannot be replied to; their conversation opens on the phone in one tap
- Sending shows the system progress and "Sent" animation
- Menu and message text sizes follow the watch setting or the sizes set on the phone
- Icons in the PebbleOS style, most of them from its own set
- Round watches laid out like the system: centred menus, and a call screen with the curved action bar
- English and French
