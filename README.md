<div align="center">

<img src="https://scrobblewall.com/img/icon.png" width="72" alt="">

# ScrobbleWall

**Turn your listening history into desktop wallpapers — from Spotify, Last.fm or any Windows player.**
Free, for Windows 10 and 11. No account required: it can keep the history on your own PC.

[Download 1.9.1](https://github.com/ijlsadleir/scrobblewall/releases/latest) ·
[Microsoft Store](https://apps.microsoft.com/detail/9nbkk63368tk) ·
[Website](https://scrobblewall.com/) ·
[What's new](https://scrobblewall.com/whats-new/) ·
[Español](https://scrobblewall.com/es/)

</div>

<br>

<img src="https://scrobblewall.com/img/hero.jpg" alt="A desktop wallpaper showing an album cover on the right and the artist name on the left">

<br>

## New in 1.9.1 — 30 December 2026

**Fixes for 1.9.** Visuals were drawn small and blurry on every PC and could
stutter: the app measured each frame wrongly. They are now sharp and adapt to
slower graphics cards in a couple of seconds. The clock, date and weather were
missing in several cases (with music playing, with Visuals on, on a second
screen): they now always show, and the time changes with the minute. In the
Microsoft Store version the wallpaper could stay stuck on an old song after an
update; the app now repairs its background engine when you open it. And the
animated wallpaper uses about half the memory for its video.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.9.1).

## New in 1.9 — 29 December 2026

<img src="https://scrobblewall.com/img/visuales-app.jpg" alt="The Visuals page of ScrobbleWall: a kaleidoscope that follows the music and a gallery of fractal styles">

**Visuals: 18 fractals that dance to your music.** Like the visuals in the music
players of the 90s, as your desktop background: spirals, tunnels, Mandelbrot and
Julia sets, mandalas, ink, a neon sunset. The kick drum sends a ring of light
through them, each part of the drawing follows its own band of the sound, and
the colours come from the album cover on your wallpaper. Any player works. Off
by default: turn them on in Visuals.

**ScrobbleWall now closes when Windows asks it to**, instead of holding up the
shutdown; the close button still only hides the window. If the app crashes, the
details are saved in a file on your PC and never sent.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.9.0).

## New in 1.8.6 — 19 December 2026

**The wallpaper rotation no longer gets stuck.** At the end of a round, when
only "Forgotten album" and "Forgotten track" were left, looking them up could
take minutes and the wallpaper stopped changing. Now "nothing to show" is
remembered for six hours, and if a search runs long the rotation moves on with
a wallpaper that is already made.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.8.6).

## New in 1.8.5 — 14 December 2026

**Apply is much faster.** The first wallpaper shows up in a second or two and
the rest are made in the background, with visible progress; wallpapers you had
just ticked are no longer lost. In the collage grids, click a period or a size
to tick a whole row or column at once. Last.fm data is kept per account.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.8.5).

## New in 1.8.4 — 7 December 2026

**Song lyrics.** The wallpaper of the song that is playing can show its lyrics
beside the cover, in the song title's typeface. With the animated background
on, the line being sung sits in the middle, brighter, and the lyrics glide up
in time with the music. That wallpaper gets a layout of its own; the others
don't change. Off by default; lyrics come from [LRCLIB](https://lrclib.net).
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.8.4).

## New in 1.8.3 — 5 December 2026

**Better artist pictures.** When Deezer has no picture of a band, or several
bands share its name, the picture now comes from Wikimedia Commons (via
MusicBrainz and Wikidata), checked against your albums so it is the band you
listen to. [Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.8.3).

## New in 1.8.2 — 5 December 2026

**Artists by minutes shows its period.** The year (or "All time") sat in the
top right corner, where the desktop clock covered it; it now sits next to the
title. [Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.8.2).

## New in 1.8.1 — 5 December 2026

**Fixes for 1.8**, after a full review of the new version. With two displays and
only one wallpaper available, the wallpaper could stop changing altogether;
while music was playing, the rotation skipped half of your wallpapers, and
"Change wallpaper now" could bring back the one already on screen. **Artists by
minutes** is more accurate: plays of songs with no known length are estimated
from the artist's average instead of counting as zero, and more songs are
matched ("Remastered" editions, titles with a note after a dash). A passing
failure while looking for an artist picture no longer leaves an album cover in
its place for a month, and the animated background preview no longer gets stuck.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.8.1).

## New in 1.8 — 4 December 2026

**Artists by minutes** is a new wallpaper: your top ten artists by estimated
listening time, with a picture beside each name. It uses your Last.fm plays and
looks up missing track lengths in MusicBrainz and Deezer. Choose a calendar year
or all time for **Your year in music** and for the new chart, and pick Top 1, 4,
8, 16 or 32 separately for each period in the collages. Previews show their
progress, and the rotation shuffles in rounds to reduce repeats.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.8.0).

## New in 1.7.2 — 30 November 2026

**Steadier wallpapers on several screens and no lost plays.** With several
monitors, a wallpaper change could stop halfway (one screen updated, the other
not) and leave temporary files behind; changes now finish. A play is no longer
lost if the history was busy at the moment it had to be recorded, and a play
already sent to Last.fm but not marked can no longer make a player look like it
"already scrobbles by itself". If there was no internet when you signed in, the
app now checks for new versions again after 15 minutes. ScrobbleWall is now an
Ombuvia product and no longer asks for donations.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.7.2).

## New in 1.7.1 — 28 November 2026

**Fixes for scrobbling and for music in the browser**, after a full review of
how plays are recorded and sent. A player could stop being scrobbled about an
hour after its first plays were sent, and the same song twice in a row could
lose its second play. Songs by small bands on YouTube are sent when your Last.fm
account already knows the song or the artist, and titles such as "Album | Song -
Artist | Label", "Song - Artist" and YouTube's "Artist - Topic" channels are
read properly. Another app or any browser video no longer hides the player that
is playing. A Spotify song skipped and followed by a long silence is no longer
sent, the same play is no longer sent twice after a long pause, and long songs
wait until they finish.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.7.1).

## New in 1.7 — 23 November 2026

**Scrobble to Last.fm from any player.** What plays in Spotify, Apple Music,
YouTube Music or any Windows player goes to your Last.fm profile, with "now
playing" — and so do music videos on YouTube, when Last.fm recognizes the song.
Connect it in Settings: last.fm opens so you can approve it, no password in the
app. No duplicates: if a player already scrobbles by itself (Spotify connected to
Last.fm, say), ScrobbleWall notices and leaves it alone, and it checks Last.fm
before sending each play. **Your year in music** is a new wallpaper — plays,
different artists and albums, your top five artists and albums and your song of
the year, for this year or any year before. And a **mini player on the desktop**
with previous, pause and next, sitting behind your windows. Also fixes repeated
plays counted while a player was stuck on "playing".
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.7.0).

## New in 1.6.4 — 19 November 2026

**Two new wallpapers with a Last.fm account.** *Loved tracks*: the last songs you
loved on Last.fm, cover by cover, with the band and the song. *What your friends
are listening to*: your Last.fm friends, whoever is playing something right now
first, refreshed every 10 minutes. Both are off by default; turn them on under
Wallpapers. **Ready for 1 December**, when Last.fm starts requiring Last.fm Pro
for API keys: ScrobbleWall's key is covered, so you need neither Pro nor a key of
your own. If Last.fm ever rejected it, the app says so clearly and keeps drawing
from this PC's history.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.6.4).

## New in 1.6.3 — 16 November 2026

**Polish and small fixes.** Background updates no longer redraw the window while
you type or drag, and keep your scroll position. Resumed songs are saved with the
right date, late Last.fm scrobbles are picked up and no play is saved twice. The
5- and 10-year "forgotten albums" designs now correctly skip what you kept
listening to. The weather no longer freezes the animated wallpaper, the cover and
image caches clean themselves up, and the tray menu follows the window's language.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.6.3).

## New in 1.6.2 — 15 November 2026

**What 1.6.1 promised now really works.** With Spotify connected, new plays are
added every half hour and the history ZIP from Spotify's email is imported on its
own. With no previous history, your top song and the small collages unlock after
5 plays. Settings shows the last play saved on your PC and warns you if recording
stopped. "Screen 2" means the same screen everywhere (clock, now playing, animated
wallpaper), and Japanese, Chinese, Korean, Thai, Hindi, Hebrew and Arabic names
render correctly.
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.6.2).

## New in 1.6.1 — 7 November 2026

**Connect Spotify.** One button: ScrobbleWall reads the recent plays the Spotify
desktop app keeps on your PC (usually a few weeks), so your wallpapers are ready
on day one — no Spotify sign-in, no password. It then walks you through asking
Spotify for your whole history and adds the ZIP on its own when you download it.
Share now also makes a vertical story (1080×1920) and a square post (1080×1080).
[Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.6.1).

## New in 1.6 — 7 November 2026

**No Last.fm account needed anymore.** ScrobbleWall can now keep your listening
history on your own PC: every track that plays in Spotify, Apple Music,
YouTube Music or any player in the Windows media controls is saved locally
(same rule as Last.fm: 30 seconds and half the track, or four minutes), and
every wallpaper type is built from it. You can also **import your Spotify
history** — the ZIP Spotify sends from its privacy page — and have years of
history on day one, or bring your whole Last.fm history to the PC.
Nothing is sent anywhere. [Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.6.0) ·
[Spotify wallpaper guide](https://scrobblewall.com/spotify-wallpaper/).

## 1.5.2 — 16 October 2026

Memory and stability fixes: bounded spectrum cache, released background layers and previews, interface sleep in the system tray while preserving pending edits, and fixes for concurrent settings and rendering. [Release notes](https://github.com/ijlsadleir/scrobblewall/releases/tag/v1.5.2).

## New in 1.5 — 11 October 2026 (1.5.1: 12 October)

A completely new window; what's playing from any Windows player, instantly — even without a Last.fm account; a free wallpaper maker in your browser ([scrobblewall.com/make](https://scrobblewall.com/make/)); and a now-playing wallpaper for Wallpaper Engine and Lively. [Full release notes](https://scrobblewall.com/whats-new/).

<img src="https://scrobblewall.com/img/app-en.jpg" alt="The ScrobbleWall 1.5 window">

## What it is

Most tools in this space make you a grid of your top albums, once, and then
you set it as your wallpaper by hand. ScrobbleWall reads your listening
history — your Last.fm profile, or the history it keeps on your PC from Spotify
or any Windows player — and **draws wallpapers itself**, at your screen's
resolution, then keeps rotating them on a timer. You pick a source and close
the window.

ScrobbleWall builds each wallpaper from your listening history. You can add an animated backdrop, including your own video. For interactive web backgrounds and other wallpaper types, see the [comparison with Lively Wallpaper](https://scrobblewall.com/vs-lively-wallpaper/).

## Sixteen kinds of wallpaper

A listening history holds more than a ranking, so the rotation is not one
picture that updates:

| | |
|---|---|
| **Playing right now** | The cover of what you are listening to, interrupting the rotation while it plays |
| **Album collage** | Your top 1, 4, 8, 16 or 32 albums |
| **Band collage** | The same, by artist |
| **Band word cloud** | Names sized by how much you played them |
| **Genre word cloud** | The same, by tag |
| **Most played track** | The one track of the period |
| **Listening clock** | 24 hours around a dial — what you play at 8am is not what you play at 1am |
| **New artist of the year** | What you discovered, not what you already knew |
| **New album of the year** | The same, by album |
| **Forgotten album** | Something you played to death once and have not touched in years |
| **Forgotten track** | The same, by song |
| **On repeat** | What you played most times in a single day |
| **Your year in music** | Plays, top five artists and albums and the song of the year — this year or any year before |
| **Artists by minutes** | Your top ten artists by estimated listening time, for a year or all time (needs a Last.fm account) |
| **Loved tracks** | Your latest loved tracks on Last.fm (needs a Last.fm account) |
| **Friends listening** | What your Last.fm friends are playing right now (needs a Last.fm account) |

Collages, word clouds and top tracks cover the last week, month, three months, six months, year or your full history. Discovery and forgotten-music designs use their own time ranges.

<img src="https://scrobblewall.com/img/albums.jpg" alt="Album collage wallpaper">
<img src="https://scrobblewall.com/img/clock.jpg" alt="24-hour listening clock wallpaper">
<img src="https://scrobblewall.com/img/soup.jpg" alt="Word cloud of band names">

## Also

- **Scrobbling to Last.fm** from any Windows player, optional, with no duplicates of what a player already sends.
- **Song lyrics** on the now-playing wallpaper, optional, following the song line by line with the animated background on.
- **A mini player on the desktop** with previous, pause and next — behind your windows, never in the taskbar.
- **An animated background** with eight included loops, including falling lights, or a video of your own. Covers and text stay still. Opacity, colour variation and speed are adjustable. Drawing and decoding pause when the desktop is covered; lightweight checks continue and memory can remain allocated. Resource use depends on your PC, monitors and video.
  [How it works.](https://scrobblewall.com/animated-wallpaper/)
- **Clock, date and weather**, positioned in the corner you choose. Optional weather comes from Open-Meteo; requests share the selected coordinates and the connection’s public IP with the provider.
- **Your own images** mixed into the rotation, from any folder on disk.
- **Multi-monitor**: a different wallpaper per screen.
- **21 languages**, in the window and in the text drawn on the wallpapers.
- **A portable build** that keeps its settings and cache in its folder and needs no administrator rights.

<img src="https://scrobblewall.com/img/app-en.jpg" width="520" alt="The ScrobbleWall settings window">

## Getting started

1. [Download the normal or portable ZIP](https://github.com/ijlsadleir/scrobblewall/releases/latest) and unzip it.
2. Run `ScrobbleWall.exe`.
3. Click **Connect Spotify**, type your Last.fm username — the one in
   `last.fm/user/YOUR_NAME` — or choose **Use this PC's history** to go without an account.
4. Tick what you want in the rotation and close the window.

No password and no API key. With Last.fm, your history is already public on
your profile. Without it, ScrobbleWall keeps track of what plays on the PC, and
wallpapers unlock as plays add up.

Using Spotify? Click **Connect Spotify** (on the welcome screen or in Settings →
This PC's history): it brings in the recent plays the Spotify app keeps on the PC
and guides you through requesting your whole history from Spotify, which it adds
on its own once you download it. It does not use the Spotify API
and never asks for your Spotify password. (An optional Spotify sign-in with your
own Client ID is still there for those who prefer it.) What you play on your phone is not
on the PC: for that, Last.fm, or import Spotify's file again now and then.

## Questions

<details>
<summary><b>Why does Windows warn me about it?</b></summary>

Windows may show a SmartScreen warning for an unfamiliar download. Check that the file came from this repository’s release page. More details are [on the site](https://scrobblewall.com/#smartscreen).
</details>

<details>
<summary><b>Is there a macOS or Linux build?</b></summary>

No. Setting the desktop wallpaper is one of the least portable things an
operating system does, so this is not a small port.
</details>

<details>
<summary><b>Why is the source not here?</b></summary>

This repository is the project's home page, issue tracker and release list —
not its source. ScrobbleWall is a one-person project that is free but not open
source, and it seems fairer to say that plainly than to leave you clicking
around looking for a `src/` folder. If open source is what you need,
[Lively Wallpaper](https://github.com/rocksdanister/lively) is GPL-v3 and very
good.
</details>

<details>
<summary><b>Does it collect anything?</b></summary>

No telemetry, no analytics, no account. The history it keeps on your PC
stays on your PC. It talks to Last.fm to read your public history (or public
album and tag data) and, only if you connect it, to send your plays; to cover art sources to fetch album art, and to
Open-Meteo only if you turn the weather on. [Privacy page.](https://scrobblewall.com/privacy/)
</details>

## Bugs and ideas

Open an issue here. Screenshots help a lot, and if a wallpaper came out wrong
it is useful to say which type and which period. You can also write to
<hello@scrobblewall.com>.

---

<sub>ScrobbleWall is an <a href="https://ombuvia.com/">Ombuvia</a> product. It is not affiliated with,
endorsed by, or connected to Last.fm, CBS Interactive or Spotify. Album art belongs to
its respective owners.
<a href="https://www.last.fm/">Powered by AudioScrobbler</a>.</sub>
