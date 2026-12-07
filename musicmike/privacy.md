---
layout: default
title: Music Mike's Range Game privacy policy
app: musicmike
app_name: Music Mike's Range Game
---

# Privacy policy

<p class="updated">Music Mike's Range Game · last updated 7 December 2026</p>

## In short

Music Mike's Range Game has no account, no advertising, no analytics and no tracking, and
nothing you do in the game is sent to us. The only time anything leaves the room is if the host
chooses to bring in Music Mike with their own Claude API key: then the game's track details and
the players' names, guesses and scores go to Anthropic, the makers of Claude, so he can write
his facts and banter. That's explained below.

This policy covers the app for iPhone and iPad, which is called Music Mike on your home screen.
It is published by {{ site.developer }}, who is responsible for the app.

## Apple Music

The host's device asks for access to Apple Music so it can play the music. It uses that access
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

This is seen only by the other people in the game. The app identifier is set by Apple for this
app on your device; it can't be used to identify you in other apps.

You can turn off local network and Bluetooth access in Settings › Privacy & Security. Games in
the room won't work without them.

## The scoreboard's microphone

An iPad scoreboard can listen to the music in the room to light up its spectrum analyser. The
sound is measured as it happens and thrown away: nothing is recorded, kept or sent anywhere. If
you say no to the microphone, the scoreboard shows a stand-in display instead.

## Music Mike and Claude

Music Mike, the game's virtual host, can be brought in by the host with their own Claude API
key from Anthropic. Without a key, nothing is sent to Anthropic.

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

## Kept on your device

The app keeps a few things on your device so they're there next time:

- your name, emoji and settings, and which tips you've seen
- the playlists you've chosen
- on the host, the Claude key (in the Keychain) and a log of what Music Mike has cost

None of this leaves your device, except in your device's own backups. Deleting the app deletes
all of it.

## Children

The app collects no personal data for us, from anyone. Tracks Apple Music marks explicit are
left out unless the host chooses otherwise. Music Mike is asked to keep his banter friendly.

## Changes to this policy

If the app ever starts to handle data differently, this page will be updated before that
version is released, and the date at the top will change.

## Contact

Questions about this policy: [{{ site.email }}](mailto:{{ site.email }}).
