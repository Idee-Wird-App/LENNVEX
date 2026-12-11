# LENNVEX

[Deutsch](README.md) · **English**

**Android app for offline transcription and translation · In development by IdeeWirdApp**

LENNVEX is designed to transcribe speech and translate text directly on Android devices. Personal recordings and text are intended to stay on the device during processing.

## Development log

### December 10, 2026 · QA builds 0041 to 0057

- **Video player and controls (0041–0046).** The Start button is larger, with progress shown directly below it. Advanced settings are grouped by purpose. Short hints explain the speech recognition profile and translation options.
- **On-device translation (0047–0048).** For full transcript translation, the video player offers 150 Index target languages and language variants. We tried German, French, Filipino, and Afrikaans as targets on the Galaxy A54. In other device tests, Index translated text from a file, text recognized from an image, and a dictation sample.
- **Glass design and help (0049–0057).** The camera, microphone, and translation icons share a 3D glass style with the rest of the navigation. “Photo” opens text recognition. The player uses one button for play and pause. Dragging the triangle in the lower-right corner resizes the video panel. Fullscreen is available from the media controls. Small info icons explain the player and project overview. They can be hidden in settings.

**Device test with QA 0057.** We transcribed a 41-second film clip and translated it into German. After restarting the app, we reopened the video and both texts. The exported TXT file matched the saved translation byte for byte. With a second video, we displayed both subtitle tracks and exported them as two SRT files with identical time ranges. For this 32-second dialogue, the full translation appeared after about 65 seconds and the subtitles after about 71 seconds.

### December 10, 2026 · QA build 0040

The video player's new Options menu offers three choices after you open a file. You can transcribe the audio, translate the transcript, or show video subtitles. The relevant settings appear once you choose an option. A single Start button begins processing, and a bar shows progress.

On an Android device, transcription with automatic language detection and translation of a saved English transcript into German both reached 100 percent.

### December 9, 2026 · QA builds 0038 and 0039

We opened an English video, transcribed it, and generated German subtitles. The player displayed the original and the translation separately or together. We reopened the saved work after restarting the app.

After updating the export dialog, we saved the original and translated subtitles as separate SRT files. The time ranges matched across both files.

### November 30, 2026

We improved readability on the text recognition (OCR) and translation screens. While in airplane mode, we transcribed an English recording on the device, translated it into German, saved it, and exported it as text.

### November 27, 2026

We published the project page with the first player preview and reviewed the updated Nano Glass controls on an Android device.

## What's next

Next, we’ll check how to prevent unnecessary captions during silent passages. Then we’ll measure processing time again on the same dialogue. More dialogue samples and language pairs will follow.

## First app preview from November 27, 2026

<img src="lennvex-player-vorschau.png" alt="Edited preview of the LENNVEX player with Nano Glass controls" width="360">
