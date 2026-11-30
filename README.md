# Visitor Photo Slideshow

Visitors open a web page on their phone, enter their name, tick a consent box and upload photos. As soon as the upload finishes, the photos play on a smart TV or computer display, each for a set number of seconds. When a visitor comes back, their earlier photos play again after the new ones.

**Deployed link:** not deployed yet. See [Deploying](#deploying).

| Upload page (phone) | Display page (TV) |
| --- | --- |
| ![Upload page: new visit, visitor code, returning visit](docs/up1.png) (docs/up2.png) (docs/up3.png) | ![Display page: idle screen and a photo playing](docs/display.png) |

## How it works

- **Upload page** (`/`): name, photos (JPEG, PNG or WebP, up to 10 × 10 MB), and a required consent tick. A new visitor gets a short visitor code such as `DH0R-JHTF`. The phone remembers it, and it can be typed in on another device.
- **Display page** (`/display?key=…`): open this full screen on the TV. It shows each photo for `SLIDE_SECONDS` with the visitor's first name, and an idle screen with the upload address when nothing is queued.
- **Returning visitors** are recognised by their visitor code. Their new photos play first, then up to 10 earlier photos, newest first.
- **Several uploads at once** are all accepted and played first come, first served. One visitor's photos are never mixed with another's.
- **Privacy:** only first names are shown; GPS and other EXIF metadata are removed; photos are served only to displays that have the key; visitors can delete everything with their code ("Remove my photos").

Design details are in [ARCHITECTURE.md](ARCHITECTURE.md), and every assumption is in [ASSUMPTIONS.md](ASSUMPTIONS.md).

## Tech stack

- **Node.js 22.13+** with **Express 4**
- **multer** for multipart uploads (streamed to disk)
- **sharp** to validate, resize and re-encode images
- **SQLite** through Node's built-in `node:sqlite` (no separate database server)
- **Server-Sent Events** to push slides to the display
- Plain HTML, CSS and JavaScript for the two pages (no build step)
- Tests: `node:test` and **supertest**

## Setup and run

Requires Node.js 22.13 or newer (`node --version`).

```bash
git clone <this repo>
cd visitor-slideshow
npm install
cp .env.example .env        # then set DISPLAY_KEY to a long random string
npm start
```

The console prints both addresses:

```
Upload page:  http://localhost:3000/
Display page: http://localhost:3000/display?key=<your DISPLAY_KEY>
```

1. On the TV or display computer, open the display address in a browser and make it full screen (F11).
2. Visitors on the same network open the upload address on their phones, using the computer's LAN IP instead of `localhost` (for example `http://192.168.1.20:3000/`). You can put it on a QR code at the venue.

All settings are in [.env.example](.env.example): port, display key, data folder, seconds per slide, upload limits and how many earlier photos to replay.

## Tests

```bash
npm test
```

26 automated tests (`test/`), running in about a second:

| Area | What is checked |
| --- | --- |
| Visitors | New visitor gets a code and plays immediately; returning visitor's new photos play before earlier ones; replay cap and newest-first order; sloppy code input (`dh0rjhtf`) accepted; unknown code rejected with nothing saved |
| Consent and form | Missing or false consent refused; name required, max 50 characters; at least one photo |
| File validation | JPEG/PNG/WebP accepted and stored as JPEG ≤ 1920×1080; EXIF GPS removed; text file renamed `.jpg`, GIF, animated WebP and truncated JPEG rejected; one bad file rejects the whole upload; over-size files return 413; too many files return 400; temporary files always removed |
| Concurrency | 8 simultaneous uploads all succeed, with unique codes, no lost photos, no interleaving and correct wait times |
| Queue | Slide timing, first come first served, wait-time maths, removal of a deleted visitor |
| Display access | Photos and event stream need the key; stream pushes slides; internal IDs not exposed; path traversal returns 404 |
| Deletion | Deletes rows, files and queued slides, takes the visitor off screen at once, and the code stops working |

### Manual browser check (headless Chrome, 26 Nov 2026)

Run against a real server with `SLIDE_SECONDS=3`, one TV page (1280×720) and three phone pages (390×844).

| Step | Expected | Result |
| --- | --- | --- |
| Open display with key, queue empty | Idle screen with upload address | Pass |
| Submit without ticking consent | "Please tick the consent box" | Pass |
| Upload a text file named `fake.jpg` | `"fake.jpg" is not a readable image.` | Pass |
| Upload 2 photos as Asha Rao | Visitor code shown, TV shows "Welcome, Asha!" | Pass |
| Second phone uploads as Bo meanwhile | "will play in about 5 seconds" | Pass |
| Asha uploads again on same phone | "Welcome back", code not re-shown, "2 from your earlier visits" | Pass |
| Watch TV captions | "Welcome, Asha!" → "Welcome, Bo!" → "Welcome, Asha!" → "Asha · from an earlier visit" → idle | Pass |
| Third device enters Asha's code typed as lower case without dash | Recognised, "3 from your earlier visits" | Pass |
| "Remove my photos" | "4 photo(s) deleted", TV leaves Asha's photo at once | Pass |
| Display with wrong key | "Cannot connect… Check the display key" | Pass |

## Deploying

Any host that runs a long-lived Node process with a persistent disk works (for example Railway or Render with a volume, or a small VM). Set `DISPLAY_KEY` and point `DATA_DIR` at the persistent volume. Serve it over HTTPS so uploads from phones are encrypted. Serverless platforms are not suitable, because the slideshow queue and the display connections live in the server process.

## Project files

```
server.js              starts the server
src/app.js             routes: upload, delete, display stream, photos
src/images.js          image validation and re-encoding (sharp)
src/slideshowQueue.js  the shared play queue
src/visitorCode.js     visitor code generation, normalisation, hashing
src/db.js              SQLite schema and queries
src/config.js          settings from environment variables
public/                upload page and display page
test/                  automated tests
```
