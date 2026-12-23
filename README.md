# Ad Marker for X (Twitter)

**English** | [Português](README.pt-BR.md)

Browser extension that shows which posts on X (Twitter) are ads. It works in Brave, Chrome, Edge and other Chromium browsers.

X made promoted posts look almost the same as normal ones, and the "Ad" label is often missing. This extension fades sponsored posts, turns them black and white and adds a small "Advertisement" label, so you can skip them without being drawn to them. Rest the mouse on an ad to see it normally.

It does not block or remove ads. It is CSS only: no JavaScript, no data collection, no network requests.

![X feed without and with the extension: the promoted post is faded and labeled](screenshot.png)

## Install

1. Download `ad-marker-for-x.zip` from the [latest release](https://github.com/pedrohvsouza/x-ad-marker/releases/latest) and unzip it.
2. Open `brave://extensions`, `chrome://extensions` or `edge://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the unzipped folder. Keep the folder: the browser loads the extension from it.
4. Reload any open X tabs.

Requires Chromium 120 or later. It does not update by itself: to update, replace the files in the folder and click reload on the extensions page.

## How it detects promoted posts

Any one of these is enough:

- X's own ad label, when it is there;
- a link with `twclid`, the click id X adds to ad links;
- a post with an author but no date: X shows the date on normal posts and leaves it out on ads.

X can change its page at any time and break this. If an ad is not marked, or a normal post is, [open an issue](https://github.com/pedrohvsouza/x-ad-marker/issues).

It does not mark promoted trends, promoted accounts in "Who to follow", or paid partnerships declared by creators.

## Customize

Change `opacity: 0.35` in `style.css`: the lower the number, the more faded the ad.

## Privacy

No data is collected. See [PRIVACY.md](PRIVACY.md).

Independent project, not affiliated with X Corp.
