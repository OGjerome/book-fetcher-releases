# Book Fetcher

The iPhone and Mac apps of Book Fetcher, ready to install. They are clients of a Book Fetcher server, which you have to
run yourself. This repository only holds the apps, not their code.

## iPhone

Add this source once in SideStore or LiveContainer, then install Book Fetcher from it:

```
https://raw.githubusercontent.com/OGjerome/book-fetcher-releases/main/altstore.json
```

The app tells you when a new version is out. Install it from the same source.

## Mac

1. Download the file that ends with `-mac.zip` from the
   [latest release](https://github.com/OGjerome/book-fetcher-releases/releases/latest), open it, and move the app to
   Applications.
2. Open the app. macOS blocks it, because it is not notarized by Apple.
3. Go to System Settings > Privacy & Security and click **Open Anyway**.

After that, the app looks for a new version once a day and offers to install it.

## Sources

[`sources/index.json`](sources/index.json) is the list of the sources that a Book Fetcher server can install. Each one only
describes how to search a site that belongs to someone else.
