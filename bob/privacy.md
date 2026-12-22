---
layout: default
title: Bleeding Obvious privacy policy
app: bob
app_name: Bleeding Obvious
---

# Privacy policy

<p class="updated">Bleeding Obvious · effective date 22 December 2026</p>

Bleeding Obvious is made by {{ site.developer }}, an independent developer. This policy explains
what happens to your information when you use the app.

## What I collect

Nothing. I don't run any servers, and the app contains no analytics, advertising or tracking.

## Playing games

Players on the same network connect directly to each other. Player names and answers are shared
only between the devices in that game and aren't stored after the game ends.

## Purchases

Purchases are handled entirely by Apple on iPhone, iPad and Mac, and by Google Play on Android.
I don't receive your payment details.

## Bob, the referee (optional)

Bob isn't available in the Android version of Bleeding Obvious: the Android app has no AI features
and sends nothing to Anthropic.

On iPhone, iPad and Mac: Bob is off unless the host adds their own Anthropic API key and agrees to
share game data with Anthropic. When Bob is on, the host's device sends data straight to
Anthropic's API, using the host's key:

- Check Answer and Ask Bob: the question, the round details and the answers, when the host taps
  them.
- Spelling checks: the round's questions and everyone's answers, when answering closes.
- Round commentary (if on): the questions, answers, points and leaderboard, including players'
  names if "Mention players by name" is on. If it's off, players are called "Player 1",
  "Player 2" and so on, and names never leave the device.

Nothing is sent to me. The key is stored in the device's Keychain and never leaves it except to
Anthropic. Removing the key stops all sharing. Anthropic handles this data under its
[privacy policy](https://www.anthropic.com/legal/privacy).

## Checking for updates

On iPhone, iPad and Mac, the app asks Apple's App Store whether there's a newer version when you
open it, and when you come back to it after 12 hours or more. The request carries only the app's
ID, your country or region and the time, nothing about you or your games. If there's a newer
version, the app offers to open the App Store, but never during a game. Apple handles the request
under its [privacy policy](https://www.apple.com/legal/privacy/).

On Android, the app asks Google Play in the same way, through the Play Store on your device, and
offers to open Google Play. Google handles that under its
[privacy policy](https://policies.google.com/privacy).

## Children

The app doesn't knowingly collect personal information from anyone, including children.

## Changes

If this policy changes, the updated version will be posted on this page with a new effective date.

## Contact

Questions about privacy: [{{ site.email }}](mailto:{{ site.email }}).
