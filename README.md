# Garage Gym Log

Single-file, no-dependency workout tracker for a garage gym (rack, barbell, adjustable dumbbells, bench, bands, rower). 4-day upper/lower split.

## Deploy
1. Create a repo, upload `index.html` and this README.
2. Settings → Pages → deploy from `main` / root.
3. Open the URL on your phone and Add to Home Screen.

## Features
- Exercise library (~70 moves, filter by muscle group and equipment) with a swap button on every exercise and add-your-own custom sessions
- Muscle-group recommender: weekly set counts, least-trained group, and a suggested session you can add in one tap
- Exercise snacks: 1–5 min guided movement breaks (posture, mobility, strength, energy), packs like Posture Reset and Serratus Builder, daily goal tracking, and a quick-snack picker
- Posture focus: serratus, lower/mid-trap and rotator-cuff work for winged scapula and rounded shoulders, a pre-workout shoulder primer, and a pull-vs-push set check
- Upper A / Lower A / Upper B / Lower B with form cues
- Auto rest timer (beep + vibration), supersets get shorter rests
- Double progression: auto-suggests next weight from last session
- Warm-up ramp and plate calculator for barbell lifts
- PR detection (Epley e1RM), volume chart, session history
- Deload-week toggle, interval timer for rower finishers, 1RM estimator
- Screen wake lock, dark mode, JSON/CSV export and JSON import

Edit the `P` array at the top of the script to change exercises. Data is stored in browser localStorage, so export regularly.
