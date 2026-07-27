# YouTube Summary

A simple tool for turning useful YouTube videos into notes you can return to.

## Product plan

### Future product flow

1. A user connects a specific YouTube playlist.
2. The app detects when a new video is added.
3. It retrieves the video title, URL, and transcript.
4. It summarizes the video using the user's instructions.
5. The formatted summary is displayed and saved on the website.
6. Later, the app may create a matching note in Apple Notes.

## Delivery roadmap

### Phase 1 — Static interface (current)

The first version is intentionally a visual prototype. It includes:

- A YouTube URL input
- A text area for custom summary instructions
- A **Summarize video** button
- A formatted sample summary preview

It does not yet connect to YouTube, use AI, save data, watch playlists, or create Apple Notes.

### Phase 2 — Single-video summarization

Accept one manually pasted YouTube URL, retrieve its title and transcript, generate a structured summary using the user's instructions, and show the result.

### Phase 3 — Summary library

Save every generated summary in the application. Let users browse their previous summaries and search them by title, content, or video URL.

### Phase 4 — Playlist automation

Let a user choose a YouTube playlist, detect new videos added to it, and automatically run the summary workflow.

### Phase 5 — Apple Notes integration

Optionally create an Apple Notes note containing the video title, YouTube link, and structured summary.
