# Akshara Guide

*You, made of words*

**Live website:** https://nabarunmaity.github.io/akshara/
**Created by:** Nabarun Kumar Maity

---

## Contents
1. [About Akshara](#about-akshara)
2. [What it can do](#what-it-can-do)
3. [How to use it](#how-to-use-it)
4. [How it works](#how-it-works)
5. [Privacy and safety](#privacy-and-safety)
6. [Limitations](#limitations)
7. [Common problems](#common-problems)

## About Akshara
Akshara turns a photo into a portrait made of words. The animation starts close on the words and slowly zooms out to reveal the person. It can be used to make a personal greeting for someone special.

## What it can do
| Feature | Options |
|---|---|
| Messages | I love you, Happy birthday, Miss you, Thank you, or your own text |
| Languages | Searchable list of more than 60 languages for "I love you", with fewer for other messages |
| Colours | Black & white, Warm brown, Rose, Original |
| Extras | Background removal, soft glow, floating hearts, final line (up to 40 characters) |
| Output | A 15-second video without sound |

## How to use it
1. Open the website and click **Upload picture**.
2. Keep **Remove background** ticked if you want only the person.
3. Choose a message. For your own text, type it, one language per line.
4. Choose your languages.
5. Pick a colour and any extras.
6. Click **Create**.
7. Optional: after the zoom finishes, tap the eyes or smile to make them glow.
8. Click **Download video** and keep the screen open while it records.

**For a better result,** use a clear, well-lit photo in which the person stands out from the background.

## How it works
1. Your browser reads the photo you choose.
2. If background removal is on, Google's MediaPipe Selfie Segmentation finds the person.
3. The photo is recoloured in the style you picked.
4. Rows of your chosen words are drawn, and each letter takes its colour from the photo underneath.
5. The animation is drawn on an HTML canvas, and the browser records it as a video.

**Built with:** HTML, CSS, JavaScript, Canvas and MediaPipe. Hosted on GitHub Pages.

## Privacy and safety
- Your photo is processed on your own device. Akshara does not upload or store it.
- Akshara has no sign-up, and its code sets no cookies.
- The background remover is downloaded from jsDelivr, an outside service. Like any web server, it receives technical details such as your IP address.
- The website is hosted by GitHub, which may also record visitor details such as IP addresses.
- No online service can promise complete security.

**Please use it responsibly.** Use photos of other people only with their permission, and do not use Akshara to embarrass, harass or mislead anyone.

## Limitations
- Background removal may be rough around hair and may keep other people or objects.
- Video is saved as MP4 or WebM, depending on the browser. Some apps may not accept WebM.
- Translations have not all been checked by native speakers. Please verify them before sharing.
- Some phrases are worded for a particular gender.
- The glow does not find the face automatically.

## Common problems
| Problem | What to try |
|---|---|
| Photo does not open | Use a JPG or PNG file |
| Background is not removed | Check your internet connection and try again |
| Face is not clear | Use a brighter, closer photo |
| Video does not download | Try an up-to-date version of Chrome, or use your screen recorder |
| Some letters show as boxes | Your device may lack the font for that language; try another device or remove that language |

---
© 2026 Nabarun Kumar Maity
