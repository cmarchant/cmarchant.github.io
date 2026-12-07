---
layout: default
title: Music Mike's Range Game support
app: musicmike
app_name: Music Mike's Range Game
---

# Support

Questions, problems or ideas: email [{{ site.email }}](mailto:{{ site.email }}). Say which
device you're playing on and what happened, and I'll get back to you.

## How do I start a game?

One device hosts and plays the music: an iPhone, or an iPad as the scoreboard. On the host,
choose Host a game. Everyone else opens the app on their own phone, enters their name and
chooses Join a game. Up to 12 can play.

## Do I need Apple Music?

Only the host plays the music, so only the host needs it. Without an Apple Music subscription
every track plays its free 30-second preview. With one, you can hear the whole track, just the
intro, or a clip of the length you choose.

## Players can't find the game

- Everyone needs to be on the same Wi‑Fi network, with Bluetooth on.
- Each device needs local network access: Settings › Privacy & Security › Local Network ›
  Music Mike.
- Or turn on Remote in the host's lobby: players can then join with the game's code, typed or
  scanned from the QR code, under Join a game › Remote.

## Can people play from somewhere else?

Yes. In the lobby, turn on the Remote switch at the top of the players. Players elsewhere
choose Join a game › Remote and enter the game's code. They need to be signed in to Game Center. Up to 8 of the 12 players can be remote.

## What does the iPad scoreboard do?

It shows the game for the whole room: the record turning while the track plays, everyone's
answers at the reveal, the leaderboard and the awards. It doesn't play itself. Use AirPlay or
screen mirroring to put it on a TV. Choose Scoreboard when the app opens on the iPad.

## Who is Music Mike, and what's a Claude key?

Music Mike is the game's virtual host. He introduces every round. With a Claude API key on the
host device, he also tells you a fact about each track, comments after every round and presents
the awards. The game plays just the same without him.

To get a key:

1. Go to [platform.claude.com](https://platform.claude.com) and sign up or log in.
2. Add some credit under Billing. $5 is plenty for many games: each fact or comment costs a
   fraction of a penny.
3. Under API keys, create a key and copy it. It starts sk‑ant‑.
4. In the app, open Game options › Music Mike › Bring in Music Mike, paste the key and choose
   Add key.

While he's on, the host's device sends Anthropic the track details and the players' names,
guesses and scores. See the [privacy policy](../privacy/).

## Are explicit tracks played?

Not unless you choose to. Tracks Apple Music marks explicit are skipped by default; turn on
Explicit lyrics under Game options › Playlist to include them.

## How does the scoring work?

Your guess is a range of years. If the track's year is in your range, you score: the tightest
right range in the round scores 100, and wider ones score less. The exact year earns 50 more. A
range that misses scores nothing. Feeling sure? Play Double Down to double your points for the
round, a set number of times a game.
