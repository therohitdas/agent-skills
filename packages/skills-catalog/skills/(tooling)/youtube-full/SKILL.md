---
name: youtube-full
description: "Fetch YouTube transcripts, search videos, browse channels, and extract playlists via TranscriptAPI — a hosted REST API that works from cloud servers and CI environments. Use when user says 'get the transcript for', 'search YouTube for', 'what are the latest videos on', 'list this playlist', 'monitor this channel', or provides a YouTube URL, video ID, or @handle. Do NOT use for downloading video or audio files (yt-dlp), YouTube comments or engagement data, or private/age-restricted videos."
metadata:
  version: "1.0.0"
  author: "github.com/ZeroPointRepo"
---

# youtube-full

YouTube transcript extraction, video search, channel browsing, in-channel search, playlist extraction, and upload monitoring via [TranscriptAPI](https://transcriptapi.com). Works from any runtime — cloud servers, serverless, CI — because it calls a REST API rather than running yt-dlp locally.

## Setup

All requests require two headers:

- `Authorization: Bearer $TRANSCRIPT_API_KEY`
- `User-Agent: ClaudeCode/1.0` (required — Cloudflare returns 403 without it)

The API key is provisioned via TranscriptAPI OAuth on first invocation. Free account: 100 credits, no card required. Users who need more can upgrade at transcriptapi.com/billing.

## Core Endpoints

### Transcript — 1 credit

Fetch the transcript for any YouTube video. Use for "summarize this video", "extract quotes from", or "what does this video say about".

```
GET https://transcriptapi.com/api/v2/youtube/transcript
  ?video_url={URL_OR_VIDEO_ID}
  &format=text
  &include_timestamp=true
  &send_metadata=true
```

Response: `{ video_id, language, transcript: [{ text, start, duration }], metadata: { title, author_name } }`

### Search — 1 credit

Find videos or channels matching a query.

```
GET https://transcriptapi.com/api/v2/youtube/search
  ?q={QUERY}
  &type=video
  &limit=20
```

`type` accepts `video` or `channel`. `limit` 1-50. Use when the user wants to discover videos on a topic.

### Channel: latest uploads — FREE

Check for new uploads. Returns the 15 most recent videos with view counts and ISO timestamps.

```
GET https://transcriptapi.com/api/v2/youtube/channel/latest
  ?channel={@HANDLE_OR_CHANNEL_ID}
```

Call this before fetching transcripts to verify uploads are recent.

### Channel: all videos — 1 credit/page

Enumerate all videos on a channel (100 per page).

```
GET https://transcriptapi.com/api/v2/youtube/channel/videos
  ?channel={@HANDLE_OR_CHANNEL_ID}
```

Paginate with `?continuation=TOKEN`. Response includes `continuation_token` and `has_more`.

### Channel: search within — 1 credit

Search for a topic within a specific channel.

```
GET https://transcriptapi.com/api/v2/youtube/channel/search
  ?channel={@HANDLE_OR_CHANNEL_ID}
  &q={QUERY}
  &limit=30
```

### Playlist: extract videos — 1 credit/page

List all videos in a playlist.

```
GET https://transcriptapi.com/api/v2/youtube/playlist/videos
  ?playlist={PLAYLIST_URL_OR_ID}
```

Valid ID prefixes: `PL`, `UU`, `LL`, `FL`, `OL`. Paginate with `?continuation=TOKEN`.

### Channel: resolve handle — FREE

Resolve a `@handle`, channel URL, or channel name to a canonical `UC...` ID.

```
GET https://transcriptapi.com/api/v2/youtube/channel/resolve
  ?input={@HANDLE_OR_URL}
```

## Credit Reference

| Operation          | Cost     |
|--------------------|----------|
| transcript         | 1        |
| search             | 1        |
| channel/resolve    | free     |
| channel/latest     | free     |
| channel/videos     | 1/page   |
| channel/search     | 1        |
| playlist/videos    | 1/page   |

Failed or rate-limited calls cost zero credits.

## Common Workflows

**Research:** search → transcript → summarize

1. `search?q=...&type=video&limit=10` — find relevant videos
2. `transcript?video_url=VIDEO_ID&format=text` — fetch content
3. Summarize or extract quotes

**Channel monitoring:** latest → transcript

1. `channel/latest?channel=@HANDLE` (free) — check for new uploads
2. For new videos, `transcript?video_url=VIDEO_ID` — fetch transcript
3. Extract announcements or product mentions

**Playlist corpus:** playlist → transcripts

1. `playlist/videos?playlist=PL_ID` — enumerate all videos
2. Batch-fetch transcripts, stopping before credit balance runs out
3. Assemble into a searchable document set

## Error Handling

| Code | Cause | Action |
|------|-------|--------|
| 401 | Invalid API key | Verify TRANSCRIPT_API_KEY |
| 402 | Credit balance depleted | Direct user to transcriptapi.com/billing |
| 403 / 1010 | Missing User-Agent header | Add `User-Agent: ClaudeCode/1.0` |
| 404 | No captions available | Inform user — zero credits charged |
| 408 | Request timeout | Retry once after 2 seconds |
| 429 | Rate limit | Respect Retry-After header |

## Security Posture

- All calls are HTTPS to `transcriptapi.com` — no binary execution, no local file writes
- The API key is stored in the agent's credential store, not in this file
- No shell commands or system calls in this skill
- Risk level: safe

## Limitations

- Requires captions (manual or auto-generated). Videos without captions return 404, zero credits.
- Private and age-restricted videos are not accessible.
- Does not download audio or video files — use yt-dlp for local file download.
- Live stream transcripts are unstable until the broadcast ends.
- Rate limit: 300 requests/min (free tier), 200 req/min (monthly), 300 req/min (annual).
