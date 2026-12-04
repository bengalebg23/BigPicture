# Big Picture

A single-file PWA for stepping back from the day-to-day: the year in chapters, four priorities with one small step each, and a look back at what's moved.

- **Year**: month ribbon and swipeable chapter cards with countdowns and optional photos
- **Focus**: one card per priority showing just the next step; tick it and the next lined-up step appears
- **Look back**: steps done by month, plus past chapters

## Setup

1. Create a Firebase project and add a web app; enable Firestore.
2. Paste the web config into `FIREBASE_CONFIG` at the top of the script in `public/index.html`.
3. Deploy: `firebase deploy --only hosting` (add `--project <id>` or run `firebase use --add` first).

Data lives in Firestore at `bigpicture/main`, with chapter photos in `bigpicture_photos/{chapterId}`. Without a config, it saves to the device only.
