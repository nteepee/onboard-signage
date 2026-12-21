# Video playback on a moving vehicle

**Android · Kotlin · Media3 · Room**

On a coach, the screen needs to keep playing as mobile coverage comes and goes. I built an Android player that can use a locally stored schedule and video cache between updates.

![Onboard TV workflow. Plan the playlist, cache media, then play on board.](assets/workflow.png)

## How it works

A schedule describes what should play. The player stores the last retrieved configuration locally and uses a media cache for video. Playback can start from material already on the device while the app looks for a newer schedule.

I treated background updates and playback as separate jobs. The update worker retrieves the latest configuration. The foreground player decides what to show using the schedule and the media it can access.

## A scenario I design for

A useful field test is to load a playlist, disconnect the device and restart the player. Then reconnect it and check whether a revised schedule arrives. Those two checks exercise different parts of the product.

## The trade-off

Cached media can keep the screen active during a connection gap. Freshness still depends on a successful update, and a new device needs an initial download.

---

[Phil Nguyen](https://github.com/nteepee) · [Next case study · Marketing OS](https://github.com/nteepee/marketing-operations) · [Portfolio](https://profile.philng.name.vn/)
