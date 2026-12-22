---
layout: default
title: Music Mike's Range Game privacy policy
app: musicmike
app_name: Music Mike's Range Game
---

# Privacy policy

<p class="updated">Music Mike's Range Game · last updated 22 December 2026</p>

## In short

Music Mike's Range Game has no account, no advertising, no analytics and no tracking, and
nothing you do in the game is sent to us. The only time anything leaves the room is if the host
chooses to bring in Music Mike with their own Claude API key: then the game's track details and
the players' names, guesses and scores go to Anthropic, the makers of Claude, so he can write
his facts and banter. That's explained below. The app also asks Apple's App Store (or Google
Play, on Android) whether there's a newer version, and on Android, hosting is a one-off purchase
through Google Play.

This policy covers the app for iPhone, iPad and Mac, and the app for Android phones and tablets.
It's called Music Mike on your home screen. It is published by {{ site.developer }}, who is responsible for the app.

## Apple Music

On iPhone, iPad and Mac, the host's device asks for access to Apple Music so it can play the music. It uses that access
only to:

- load the playlists the host chooses
- check whether there's an Apple Music subscription, to decide between full tracks and
  30-second previews
- play the tracks, fetch their cover artwork, and save a game's tracks as a playlist if you ask
  it to

These requests go directly from the device to Apple. We never see them, and nothing about your
library or listening is sent to us. Apple handles them under
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

You can turn off the app's access at any time in Settings › Privacy & Security › Media & Apple
Music.

On Android, the app doesn't ask for Apple Music access and you don't need an Apple account. A
hosting phone or tablet loads public playlist links from Apple Music's catalogue, then plays
each track's 30-second preview and shows its cover artwork from Apple. Those requests go
directly from your device to Apple, and carry nothing about you.

## Playing together

Players in the same room are linked directly, over your Wi‑Fi or Bluetooth. The app asks for
local network and Bluetooth access to find and join them, and can use the camera to scan the
QR code of a game. The camera picture isn't kept or sent anywhere.

When the host turns on Remote players, people elsewhere can join with the game's code, through
Apple's Game Center. Game Center needs you to be signed in to it, and Apple handles that under
its own privacy policy.

While you play, the devices in the game share:

- the name and emoji you choose, and your colour
- your guesses, your points and your place
- a random code made from your device's app identifier, so that if you drop out and rejoin you
  get your seat and score back

This is seen only by the other people in the game. On iPhone, iPad and Mac the code is made from
the app identifier Apple sets for this app on your device; on Android the app makes it at random.
Neither can be used to identify you in other apps.

Android phones and tablets join over your Wi‑Fi only (not Bluetooth or Game Center). An Android
host shows a QR code that carries its address on your Wi‑Fi network, so that other phones in the
room can join. It means nothing outside that network.

You can turn off local network and Bluetooth access in Settings › Privacy & Security (on
Android, in the app's permissions in Settings). Games in the room won't work without them.

## The scoreboard's microphone

An iPad scoreboard can listen to the music in the room to light up its spectrum analyser. The
sound is measured as it happens and thrown away: nothing is recorded, kept or sent anywhere. If
you say no to the microphone, the scoreboard shows a stand-in display instead. The Android app
doesn't use the microphone.

## Music Mike and Claude

Music Mike, the game's virtual host, can be brought in by the host with their own Claude API
key from Anthropic. Without a key, nothing is sent to Anthropic. This is on iPhone, iPad and Mac
only: the Android app never contacts Anthropic, and doesn't show anything Claude has written,
even in a game hosted on an iPhone or iPad.

With a key, the host's device sends Anthropic:

- each track's title, artist, album and year, to get a fact about it
- after each round, the players' names, their guesses, whether they were right, their points
  and the leaderboard, so he can comment on it
- at the end, the awards and who won them, so he can present them

Nothing else is sent: no contact details, no device details and no location. The requests go
straight from the host's device to Anthropic under the host's own Claude account, and Anthropic
handles them under its own terms and
[privacy policy](https://www.anthropic.com/legal/privacy). We never see them.

The key itself is kept in the host device's Keychain and is never sent to other players. The
host can remove it at any time in Game options › Music Mike.

## Buying hosting on Android

Joining a game is free. On Android, hosting a game is a one-off purchase, made through Google
Play. Google handles the payment under
[Google's Privacy Policy](https://policies.google.com/privacy), and we never see your payment
details. The app asks Google Play, through the Play Store on your device, whether
your Google account has bought it, and remembers the answer on your device.

## Checking for updates

When the app opens, and every 12 hours while it's open, it asks Apple's App Store for the latest
version of Music Mike. The request carries only the app's ID and your country's store, nothing
about you, your music or your games. If there's a newer version, the app offers to open the App
Store between games. Apple handles the request under
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

On Android, the app asks Google Play in the same way, through the Play Store on your device, and
offers to open Google Play between games. Google handles that under
[Google's Privacy Policy](https://policies.google.com/privacy).

## Kept on your device

The app keeps a few things on your device so they're there next time:

- your name, emoji and settings, and which tips you've seen
- the playlists you've chosen
- on the host, the Claude key (in the Keychain) and a log of what Music Mike has cost
- on Android, whether hosting has been bought on this device's Google account

None of this leaves your device, except in your iPhone, iPad or Mac's own backups (the Android
app is left out of backups). Deleting the app deletes all of it.

## Children

The app collects no personal data for us, from anyone. Tracks Apple Music marks explicit are
left out unless the host chooses otherwise. Music Mike is asked to keep his banter friendly.

## Changes to this policy

If the app ever starts to handle data differently, this page will be updated before that
version is released, and the date at the top will change.

## Contact

Questions about this policy: [{{ site.email }}](mailto:{{ site.email }}).
