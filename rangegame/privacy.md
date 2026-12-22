---
layout: default
title: RangeGame privacy policy
app: rangegame
app_name: RangeGame
---

# Privacy policy

<p class="updated">RangeGame · last updated 22 December 2026</p>

## In short

RangeGame has no account, no advertising, no analytics and no tracking, and nothing you do in the
game is sent to us. The app asks Apple's App Store (or Google Play, on Android) whether there's a
newer version, and on Android it asks Google Play whether you've bought hosting. On iPhone, iPad
and Mac, the only time game details leave the room is if the host chooses to add their own Claude
key (for the banter) or ElevenLabs key (for speech): then the game details below go to those
companies, under the host's own accounts. That's explained below. The Android app has no banter
or speech, so it never sends anything to them.

This policy covers RangeGame for iPhone, iPad and Mac, and RangeGame for Android phones and
tablets. It is published by {{ site.developer }},
who is responsible for the app.

## Playing together

Players in the same room are linked directly, over Wi‑Fi or Bluetooth. The app asks for local
network and Bluetooth access to find and join the other players and the scoreboard. When the host
turns on Allow remote, phones can also join over the Wi‑Fi network with the game's number or its
QR code.

Players can also play from anywhere through Apple's Game Center, with a room code. Game Center
needs you to be signed in to it, and Apple handles that under its own privacy policy.

On Android, players join over the Wi‑Fi network only (no Bluetooth or Game Center): from the list
of games nearby, the game's QR code, or its address. The app asks for local network access to do
that.

While you play, the devices in the game share:

- the name you choose, and your colour
- your ranges, hints, points and place
- a random code made by the app on your device, so that if you drop out and rejoin you get your
  seat and score back

This is seen only by the other people in the game.

You can turn off local network and Bluetooth access in Settings › Privacy & Security (on Android,
local network access is in the app's permissions in Settings). Games in the room won't work
without them.

## Banter and Claude

These are on iPhone, iPad and Mac only. The Android app has neither, and doesn't show banter
written for a game hosted on an iPhone, iPad or Mac.

The host can add their own Claude API key from Anthropic, so that an AI commentator writes a
comment on every round and lines about the players. Without a key, nothing is sent to Anthropic.

With a key, the host's device sends Anthropic:

- once a round is over, its question and answer, each player's range, whether it was right, their
  points, total and place
- the players' names, unless the host turns off Use players' names
- while a question is open, only its category, the stage of the game and how players did in
  earlier rounds, never the question or its answer

Nothing else is sent: no contact details, no device details and no location. The requests go
straight from the host's device to Anthropic under the host's own account, and Anthropic handles
them under its own terms and [privacy policy](https://www.anthropic.com/legal/privacy). We never
see them.

## Speech and ElevenLabs

On iPhone, iPad and Mac only, as the banter. The host can add their own ElevenLabs API key, so that the questions are read out, the round is
called and the banter is spoken. Without a key, nothing is sent to ElevenLabs.

With a key, the host's device sends ElevenLabs the words to be read out: the questions, the calls
as players lock in, and the banter, which can include players' names. When the host looks for a
voice, their search goes to ElevenLabs too, and the app asks ElevenLabs for the account's credit
balance. The requests go straight from the host's device to ElevenLabs under the host's own
account, and ElevenLabs handles them under its own terms and
[privacy policy](https://elevenlabs.io/privacy-policy). We never see them.

## Checking for updates

When the app opens, and every 12 hours while it's open, it asks Apple's App Store for the latest
version of RangeGame. The request carries only the app's ID and your country's store, nothing
about you or your games. If there's a newer version, the app offers to open the App Store between
games. Apple handles the request under its own privacy policy.

On Android, the app asks Google Play in the same way, through the Play Store on your device, and
offers to open Google Play between games. Google handles that under its own privacy policy.

## Buying hosting on Android

On Android, joining a game is free, and hosting one is a one-off purchase through Google Play.
Google handles the payment under its own terms and privacy policy; we never see your payment
details or who you are. The app asks Google Play on your device whether the purchase has been
made, and remembers the answer on the device so you can host without the internet. Nothing about
it is sent to us.

## Kept on your device

The app keeps a few things on your device so they're there next time:

- your name and settings, and which tips you've seen
- your Solo high scores and Daily results
- question lists you paste in, and which questions you've had recently
- on Android, whether you've bought hosting
- on an iPhone, iPad or Mac host, the Claude and ElevenLabs keys (in the Keychain, or a private
  file on some Macs), spoken lines it can use again, and a log of what the banter and speech have
  cost

None of this leaves your device, except in your iPhone, iPad or Mac's own backups (the Android
app is left out of backups). Deleting the app deletes all of it. The keys are never sent to other players.

## Children

The app collects no personal data for us, from anyone. The banter is off until the host adds a
key and turns it on; its harshest setting, Severe roasting, is crude and swears, and is chosen
by the host.

## Changes to this policy

If the app ever starts to handle data differently, this page will be updated before that
version is released, and the date at the top will change.

## Contact

Questions about this policy: [{{ site.email }}](mailto:{{ site.email }}).
