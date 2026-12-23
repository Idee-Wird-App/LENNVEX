# LENNVEX

[Deutsch](README.md) · **English**

**Android app for offline transcription and translation · In development by IdeeWirdApp**

LENNVEX is designed to transcribe speech and translate text directly on Android devices. Personal recordings and text are intended to stay on the device during processing.

## Development log

### December 23, 2026 · How a date scrambled two columns

A workshop sheet listed two jobs side by side. Halfway through a sentence, the text jumped to the other job. The cause was near the top of the page. Our software mistook part of a date for a price and skipped column sorting for the entire sheet.

In DualScan E, our Android test build, we now check the arrangement of text blocks section by section. We also take a closer look at individual characters. The diagonal stroke in Ø, for example, helps distinguish a diameter symbol from a zero.

On a Samsung Galaxy A54, the text from all seven test photos matched the reference after we standardized whitespace and line breaks and accounted for the reading order of the source document. Text recognition took 59.5 seconds in total, up from 51.4 seconds. That works out to about one extra second per page.

We also used these seven photos during development. Next we will test the same build on new documents with different fonts, numbers, tables and columns.

### December 19, 2026 · How much work can the translator skip?

For one photo containing twelve text sections, LENNVEX processed the same translation instruction twelve times. We tested whether the phone could process that instruction once and reuse the result for later sections. The app captures this state in memory before adding any document text and releases it after each document.

On a Samsung Galaxy A54, the average wait for one photo fell from about 69 to 52 seconds. Six photos took about 172 seconds instead of 230. We ran each configuration twice. All 110 responses from the optimized version matched the previous output, including known errors. These timings come from the R54 experiment using the same German test photos translated into Polish.

A shorter instruction sometimes ran faster but changed translations. We kept the full instruction. For three short texts, the CPU on this phone also beat both GPU configurations we tested.

The R55 Android test version includes the optimization and a multiple-photo picker. It reads up to two images at a time and keeps the selected order for review. Processing stays on the device. In our device test, rent and electricity kept their correct amounts after translation. Hands-on acceptance testing is still pending.

### December 18, 2026 · When the right amount lands on the wrong line

What happens if rent and electricity swap amounts in a table? The total still adds up. That’s why we’re testing whether each amount stays with its label in our Android test app.

On a Galaxy A54, we tested document photos with and without shadows and public price lists from Berlin. After we rotated one price list upright, OCR found all twelve prices we checked but returned them separately from their item numbers. Using line positions gave us nine exact matches. In the other three item numbers, OCR read a period as a comma.

We’re also testing small details such as the superscript in m² and decimal separators in prices. Processing runs locally on the device. These changes are still experimental.

### December 17, 2026 · QA 0067 and the new OCR test app

What happens when someone scans a German form on a phone set to Polish? In a simulated Polish device context, the test app suggested Polish as the translation target for German and French forms. We still need to verify the complete translation workflow.

QA 0067 introduced individual explanations for OCR settings. A photo preview shows the crop before recognition. On a Galaxy A54, we opened 100 local OCR models, including script variants. With one synthetic image per model, the app identified 94 languages correctly, left three undecided and chose three incorrectly. After whitespace normalization, 52 texts matched their references exactly.

The app identified German in six photos of printed test sheets. Whole-page recognition found all ten details on a shadowed page but lost their association with the two orders. Processing the columns separately solved that case in an earlier experiment. We are now testing how this works with automatic language selection.

### December 13, 2026 · QA builds 0061 to 0066

- **OCR options and tests (0061–0062).** Photos, images, and PDFs now have settings for page layout, binarization, and the resolution hint. We compared Otsu and Sauvola on the device.
- **Column preview (0063).** LENNVEX suggests a dividing line when the layout allows. You can move the line and check the text from each column separately before applying the result.
- **OCR languages (0064).** Text recognition runs on the device and defaults to automatic language selection. Automatic selection currently covers eight languages. A searchable list offers 100 language models for manual selection.
- **Controls and glass design (0065–0066).** Help icons sit next to the language selector, Start button, and OCR options. Pickers and dialogs now use the LENNVEX glass design with light text. Twelve automated device tests passed on the Galaxy A54.

These changes are in internal QA builds. Testing with real document photos is still pending.

### Design comparison

The screenshots show the same player view before and after the redesign. The “OCR” tile became “Foto” (Photo), with a camera icon. The navigation and Play button now use three-dimensional glass icons, and the player has a help button right where it is needed.

| Earlier design | Updated design |
| :---: | :---: |
| <a href="lenvex-design-vorher.webp"><img src="lenvex-design-vorher.webp" alt="Earlier LENNVEX design with flat icons and the OCR tile" width="275"></a> | <a href="lenvex-design-nachher.webp"><img src="lenvex-design-nachher.webp" alt="Updated LENNVEX design with glass icons, the Photo tile, and a help icon on the player" width="275"></a> |

### December 11–12, 2026 · QA builds 0058 and 0060

- **Silent sections in subtitles (0058).** We removed an unwanted silence marker from a reference dialogue. The four spoken subtitle blocks and their time ranges stayed the same.
- **On-device OCR (0060).** We tested Tesseract 5.5.5 Fast for printed text in a separate QA build. All 85 regular PDF pages in our synthetic tests were processed correctly.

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

We’ll test the new photo picker and translations with different languages, small units of measurement, receipts and multi-column documents. We’ll also check what happens if a user cancels or the phone runs low on memory.

## First app preview from November 27, 2026

<img src="lennvex-player-vorschau.png" alt="Edited preview of the LENNVEX player with Nano Glass controls" width="360">
