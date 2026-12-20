# TalentLens

**Every village has a champion. Find them with a phone.**

TalentLens is an AI sports talent assessment app. The phone camera tracks the body, counts reps live, checks form, rejects fake attempts, and creates a verifiable Talent Card. It was built by a solo developer for **CODE-AI 7** (Tamil Nadu State Level AI Hackathon), Topic 01, SIH25073, Ministry of Youth Affairs and Sports.

## The problem
Talented young athletes in rural India are rarely tested, because trained assessors and equipment are not available where they live.

## What TalentLens does
- **Live rep counting** for squats, sit-ups and push-ups, plus jump, plank and balance tests
- **Form checks** with green and red feedback on screen
- **Fake-attempt detection:** half reps, reps that are too fast, static photos and looped clips
- **Talent Card:** 0 to 99 rating, Bronze to Elite tiers, suggested sport, QR certificate, PNG and PDF export
- **Leaderboard and Scout mode** to compare athletes
- **Coach Buddy** and a yoga trainer, with English and Tamil voice
- **Offline first:** pose detection runs on the phone, and results sync when internet is available

## Download
Get the latest APK from the **[Releases page](../../releases/latest)**.

Direct link: `https://github.com/YOUR-USERNAME/talentlens-app/releases/latest/download/TalentLens.apk`

## Install on Android (6.0 or newer)
1. Download `TalentLens.apk`.
2. Open the file and allow installing from your browser or file manager if asked.
3. If Play Protect shows a warning, choose **Install anyway**. This is a hackathon prototype that is not on Google Play.
4. Allow the **camera** permission when the app asks.

## How to get good results
- Put the phone on a stand at about hip height, 2 to 3 metres away.
- For squats, stand **sideways** to the camera.
- Keep your whole body in the frame, in good light, with a plain background.
- Wear fitted clothes. Baggy clothes can confuse pose detection.
- For Tamil voice, install the voice data: Settings, then Text-to-speech, then Google, then Install voice data.

## Privacy
Video is processed on your device and is not uploaded. Only scores and basic profile details (name, college, district) are saved, and they sync to the cloud only when you are online. The QR certificate contains scores, not video.

## Limitations
- Vertical jump height is an **estimate**, not a measurement.
- The short-run sprint test is not built yet.
- Accuracy can drop in dim light, with baggy clothes, or with several people in the frame.
- Field testing on more athletes and phones is still in progress.
- The QR certificate is **tamper-evident**, not unbreakable.

## Tech stack
Flutter and Dart, on-device pose detection, a smoothing filter with calibration, SQLite for offline storage, Supabase for optional sync, text-to-speech and speech-to-text for voice.

## Roadmap
Short-run timing, more exercises, more Indian languages, batch mode for school sports camps, and a verified scout portal.

## Author
**S. Joseph Gabriel**, 3rd Year B.E. Computer Science and Engineering, S.A. Engineering College, Chennai.
Contact: [your email]

## Disclaimer
This is a prototype for assessment and demonstration. It is not a medical tool. Stop if you feel pain or dizziness.
