# Big Picture

A single-file PWA for stepping back from the day-to-day: the year in chapters, four priorities with one small step each, and a look back at what's moved.

- **Year**: month ribbon and swipeable chapter cards with countdowns and optional photos
- **Focus**: one card per priority showing just the next step; tick it and the next lined-up step appears
- **Look back**: steps done by month, plus past chapters

## Setup

1. Firebase project `bigpicture-90857` with Realtime Database (europe-west1); config is already in the file.
2. Database rules must allow read/write on `bigpicture` and `bigpicture_photos`.
3. Deploy: `firebase deploy --only hosting` (add `--project <id>` or run `firebase use --add` first).

Data lives in the Realtime Database (project `bigpicture-90857`) at `bigpicture/main`, with chapter photos under `bigpicture_photos/{chapterId}`. Without a config, it saves to the device only.
