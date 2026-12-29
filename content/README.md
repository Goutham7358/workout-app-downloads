# Workout routine catalog

This public catalog powers **Plan → Workout library** in Workout by Goutham 2.4.0+.
It currently offers **Kettlebell Full Body** and mixed **Bodyweight HIIT**.

The app downloads instructions, sets/reps, timed circuit settings, warm-ups,
cool-downs and links to form demonstrations. Adding a pack creates an editable
copy. New revisions are offered separately; existing routines, personal edits,
weekday assignments and completed logs are retained. Saved content works offline;
external video/illustrated form demos require internet. Your workout data is not
uploaded by the catalog request.

`library.json` uses `goutham-workout-library-v1`. The root revision increases with
catalog changes; each changed pack also increments its revision. Keep identifiers
stable for the same movement. Changed movements or tracking modes need new IDs.
New engine behavior requires an APK update. Public content must not include
personal health information, photos, credentials or workout logs.

Original routine descriptions are supplied under GPL-3.0-only with the app's
retained attribution terms. External form videos/pages remain their creators'
work and are linked only, never copied into this repository. This is a general
workout template, not individualized medical clearance.
