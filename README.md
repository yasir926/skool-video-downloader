# Skool Video Downloader: save Skool lessons as MP4 + free transcript

![Keep My Course: Skool video downloader with a free searchable transcript](images/banner.png)

How to download Skool videos you have access to, why the usual tricks fail, and how to fix the common problems. Maintained by the makers of **[Keep My Course](https://keepmycourse.online/)**, a free-to-try Chrome extension that saves Skool classroom lessons as MP4 and shows a free, searchable transcript.

**Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/skool-video-downloader-tr/nnlmfkoececbehonipncpnemnmajinph) (also works in Edge, Brave and Opera) · [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/skool-video-downloader-mp4/) · **Website:** [keepmycourse.online](https://keepmycourse.online/) · **45-second video:** [youtu.be/wTaH_FDaDiM](https://youtu.be/wTaH_FDaDiM)

> For personal offline study of lessons your own account can open. Course content belongs to its creator. Keep My Course is independent and not affiliated with Skool.

---

## What it does

- **Saves Skool lessons as MP4**, up to 1080p: Skool's own player, plus Loom, Vimeo and Wistia videos embedded in a lesson. YouTube lessons are saved as links.
- **Free searchable transcript** for every lesson, including embedded Loom, Vimeo and Wistia videos: search, chapters, click a line to jump, export `.txt` or `.srt`.
- **Whole course in one click** (Course Bundle): every lesson in order, in one folder, plus all transcripts of a course in one click.
- **5 free downloads** to try it, no sign-up. Runs inside your browser; your videos are never uploaded.
- English and Spanish interface. Chrome, Edge, Brave, Opera and Firefox on a computer.

## How to download Skool videos (3 steps)

1. Add the [Skool video downloader extension](https://chromewebstore.google.com/detail/skool-video-downloader-tr/nnlmfkoececbehonipncpnemnmajinph) to Chrome, Edge, Brave or Opera on a computer, or the [Firefox version](https://addons.mozilla.org/en-US/firefox/addon/skool-video-downloader-mp4/).
2. Log in to Skool, open a classroom lesson you're a member of, and press play.
3. Click the download arrow on the top-right corner of the video. A ring fills while it saves, and the MP4 lands in `Downloads/Skool Videos`, up to 1080p. Click it again while it runs to stop.

Full walkthrough with screenshots: **[How to download Skool videos](https://keepmycourse.online/how-to-download-skool-videos/)**.

## Why right-click "Save video" doesn't work

Skool's classroom player (built on Mux) streams each lesson as HLS: hundreds of small segments delivered while you watch, plus a playlist that lists them. There is no single `.mp4` URL to save. Newer lessons use separate audio and video tracks (CMAF), so grabbing one segment gives you silent video or video-less audio. Lessons that embed Loom use Loom's own player.

A Skool downloader has to:

1. Read the lesson's playlist from inside the logged-in tab.
2. Fetch every segment of the best rendition (up to 1080p).
3. Join audio and video into one MP4 on your computer.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| `403 Forbidden` when opening the video URL in a new tab | Skool's video host only answers requests that come from a Skool lesson page | Download from inside the lesson tab (an extension does this), not from a copied URL |
| Saved file has no sound, or sound but no picture | Audio and video are separate tracks on newer lessons | Use a tool that merges both tracks into one MP4 |
| Download button missing on a lesson | The lesson embeds YouTube, Vimeo or Wistia instead of Skool's player | Keep My Course saves Skool, Loom, Vimeo and Wistia lessons. YouTube lessons are saved as links by the Course Bundle |
| No icons on the video | The player hasn't loaded the video yet | Press play, or refresh the lesson page |
| Transcript is empty | The lesson video has no captions | Transcripts come from the video's own captions; the extension tells you when a video has none |
| Works on desktop, not on phone | Skool's mobile app can't run browser extensions | Use Chrome, Edge, Brave, Opera or Firefox on a computer |
| Not sure a course will fit on your drive | Course size depends on length and quality | Estimate it with the **[Skool course backup calculator](https://keepmycourse.online/skool-course-backup-calculator/)** |

## Skool transcript: search and export any lesson

![Skool transcript beside the lesson: search, chapters, click a line to jump](images/transcript.png)

Keep My Course shows the lesson's captions as a transcript beside the video: search any word, click a line to jump there, browse automatic chapters, and export `.txt` or `.srt`. It works for Skool's own player and for embedded Loom, Vimeo and Wistia videos. With the Course Bundle, one click saves the transcripts of a whole course. Paste the text into ChatGPT or NotebookLM to summarise a lesson. Free, with no limit. Details: **[Skool transcript guide](https://keepmycourse.online/skool-transcript/)**.

## Saving a whole Skool course before you cancel

Membership ending? Back up lesson by lesson, check every file plays, and keep the folder organised by module. Checklist: **[Save a Skool course before you cancel](https://keepmycourse.online/save-skool-course-before-cancelling/)**.

## Choosing a Skool downloader

There are about ten Skool downloaders. They differ on free limits, monthly vs one-time pricing, supported players and whether they ask you to sign in. An honest, dated comparison (including where we lose): **[Best Skool video downloaders](https://keepmycourse.online/best-skool-video-downloaders/)**.

Safety checks for any Skool downloader extension (permissions, publisher, what it uploads): **[Free Skool video downloader and extension safety](https://keepmycourse.online/#chrome-extension)**. The rules question, answered plainly: **[Is it legal to download Skool videos?](https://keepmycourse.online/is-it-legal-to-download-skool-videos/)** En español: **[Cómo descargar videos de Skool](https://keepmycourse.online/es/descargar-videos-de-skool/)**.

## FAQ

**Can you download Skool videos?** Yes, if your account can play them. An extension saves lessons from classrooms you're a member of as MP4. It can't open lessons your account can't.

**Is there a free Skool video downloader?** Keep My Course includes 5 free downloads with no sign-up, and the transcript is free forever. Launch deal: Lifetime Pro is 50% off, $29.99 instead of $59.99, one payment. Lifetime Pro + Course Bundle is $39.99.

**Where do the files go?** `Downloads/Skool Videos`, as MP4 files that play in any video player.

**Does it upload my videos anywhere?** No. Everything runs in your browser.

**Can I download a whole course at once?** Yes, with Lifetime Pro + Course Bundle: one click saves a whole course, in order, in one folder.

## Changelog

- **1.3.4** (20 Dec 2026): if you remove the extension, a short optional survey asks why, so we can fix it.
- **1.3.3** (16 Dec 2026): $10 upgrade from Lifetime Pro to the Course Bundle; the extension says when a video has no captions.
- **1.3.2** (15 Dec 2026): all transcripts of a course in one click (Course Bundle); transcripts for embedded Loom, Vimeo and Wistia lessons; choose your plan inside the extension; 15 fixes, including Skool tabs that were open before installing and downloads interrupted by a sleeping laptop.
- **1.3.1** (Dec 2026): sturdier Vimeo and Loom saving.
- **1.3.0** (1 Dec 2026): saves Vimeo and Wistia lessons; YouTube lessons are saved as a page of links; Spanish interface.
- **1.2.2** (29 Nov 2026): a course download carries on after a refresh, a crash or a lost connection; more Loom lessons save; sturdier file names.
- **1.2.1** (29 Nov 2026): Course Bundle, download a whole course in one click. Lifetime Pro.
- **1.0.3** (28 Nov 2026): click the download icon again to stop a download; sturdier Loom downloads.
- **1.0.2** (27 Nov 2026): first public release on the Chrome Web Store.

## Links

- Website: https://keepmycourse.online/
- Chrome Web Store: https://chromewebstore.google.com/detail/skool-video-downloader-tr/nnlmfkoececbehonipncpnemnmajinph
- Tutorial video: https://youtu.be/wTaH_FDaDiM
- Support: support@keepmycourse.online

Issues and pull requests that add troubleshooting cases are welcome. If this page helped you, a ⭐ helps other Skool members find it.
