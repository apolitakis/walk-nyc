# Changelog

## 0.4.0 — 2026-12-15
- Wander (GPS) mode: whenever nothing is playing, it plays the nearest stop you haven't heard from any tour, after a cue like "About three hundred feet to the northeast. Trinity Church." With nothing new in range it plays unheard Go deeper chapters nearby. Settings: Wander range, and Wander: include stops I've already heard.
- 428 recorded cue clips for Wander mode (uploaded to R2 on 2026-12-15).
- Fixes from a simulated-GPS test: restarting Wander no longer marks the last stop as just finished, the nearby list hides the stop that's playing, Next skips the stop being announced, stops start from the top, no distance cue under 150 ft.
- The phone voice says "September 11th" for "9/11".

## 0.3.4 — 2026-12-03
- Go deeper: 511 optional chapters under the 162 stops (about 135,000 words), each tagged with a topic and played from recorded narration.

## 0.3.3 — 2026-11-18
- Privacy page at /privacy.html (the privacy policy link for TestFlight). No change to the app itself.

## 0.3.2 — 2026-11-17
- iOS app support: when running inside the Capacitor wrapper, walking mode registers the tour's stops as native geofences so stops trigger with the phone locked, with arrivals from GPS and geofences sharing one path. Shows "You can lock your phone" in the walking banner inside the app only. No change in a normal browser.

## 0.3.1 — 2026-11-17
- First deploy to Cloudflare Pages (walk-nyc.pages.dev): feedback notes stored in the walk-nyc-feedback KV namespace, R2 bucket walk-nyc-audio ready for recorded narration.

## 0.3.0 — 2026-11-17
- Feedback notes: a pencil button saves a note with the current tour, stop, sentence and location to `/api/feedback`, queued on the phone when offline.
- Recorded narration (Kokoro, voice af_heart) streamed from Cloudflare R2, with sentence-synced transcript, lock-screen controls and phone-voice fallback.
- Moved hosting to Cloudflare Pages (from Netlify Drop).

## 0.2.0 — 2026-11-17
- Voice menu hides novelty voices and labels quality tiers; GPS and map handle a blocked environment.

## 0.1.0 — 2026-11-17
- First version: 22 tours, GPS walk mode, phone text-to-speech, transcript, map.
