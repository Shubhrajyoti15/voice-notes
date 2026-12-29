# Voice Notes

A single-file, phone-friendly voice note taker. Speak, and your words are saved as text. It was made to give an old smartphone a new job.

No account, server or build step is needed to use it. It is one `index.html` file.

## Features

| Feature | What it does |
|---|---|
| Record | Tap the mic to start and tap again to stop. The words are saved as a note. |
| Live text | Shows your words in a scrolling box while you speak. |
| Timer | Shows the recording time. Recording stops at 10 minutes. |
| Edit | Records more speech and adds it to an existing note. It does not edit text by typing. |
| Search | Filters notes by their text. |
| Delete | Removes a note after a second tap to confirm. |
| Share | Sends one note to another app, or copies it if sharing is unavailable. |
| Download all | Saves every note, with dates, to one `.txt` file. |
| Full screen | Hides browser bars where the browser allows it. |
| Draft recovery | Restores unsaved speech text when the app is reopened. |
| Screen awake | Tries to stop the screen sleeping while recording. |
| Light and dark | Follows the phone’s theme. |

A note’s title is taken from the start of its text.

## Use cases

- Capture ideas, to-do items and reminders
- Keep a daily journal
- Draft messages, articles or study notes by speaking
- Run a dedicated note-taking device on an old phone

## Setup

1. Upload `index.html` to a GitHub repository.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` in Chrome.
4. Allow microphone access.
5. Optional: choose **⋮ > Add to Home screen**.

## Requirements

- A browser with speech recognition. Chrome on Android is the suggested choice.
- Microphone permission.
- An internet connection to load the page. Speech recognition may also need one.

Speech is recognised in the browser’s language setting.

## Storage and privacy

- Notes are stored as text in the browser’s local storage, on that device.
- The app does not save audio.
- The app has no analytics or ads.
- The browser’s speech service may process your audio online under its own policy.
- Shared notes and downloaded files are outside the app’s control.
- GitHub hosts the page and may log visits.

## Pros

- Free and simple, with one file
- No sign-up to use the app
- Notes are not uploaded by the app
- Works on many older phones with a suitable browser

## Cons

- No offline loading support
- No sync or automatic backup
- Downloaded files cannot be imported back
- No typing or correcting of note text
- No AI summaries
- Recognition accuracy varies with language, accent and noise
- Full screen may close when the microphone starts
- Browser storage is limited, typically to about 5 MB per site

## Security and known risks

This is based on a basic code review, not a professional security audit.

| Risk | How to reduce it |
|---|---|
| Notes are not encrypted by the app and there is no app PIN | Use a screen lock and do not store sensitive information |
| Other GitHub Pages projects under the same username can read the notes | Host only code you trust |
| Someone who takes over the GitHub account could change the app | Use a strong password and two-factor authentication |
| Clearing site data or resetting the phone erases notes | Use **Download all** regularly |
| Old phones may no longer get security updates | Keep banking and personal accounts off the device |
| Audio may be processed by an online speech service | Avoid confidential conversations |

Protections in the code: note content is displayed as plain text, and a Content Security Policy blocks background network requests made by the page. This does not cover the browser’s speech service or anything you share.

## Responsible use

Get permission before recording other people.
