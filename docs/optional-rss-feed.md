# Optional: Self-Hosted Podcast RSS Feed

Deliver generated episodes to your phone's podcast app instead of (or in addition to) receiving MP3 files directly. Any small HTTP server that can serve static files works.

## Setup

1. **Pick a server** reachable from your listening devices — a home server, NAS, VPS, or the machine running your agent. If devices are outside your LAN, a mesh VPN (Tailscale, WireGuard) is the simplest private option — podcast apps just need to fetch a URL.

2. **Serve a directory.** Example with nginx in Docker:

   ```bash
   mkdir -p /data/podcasts
   docker run -d --name podcast --restart unless-stopped \
     -p 8090:80 -v /data/podcasts:/usr/share/nginx/html:ro nginx:alpine
   ```

3. **Create the feed** at `/data/podcasts/rss.xml`:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <rss version="2.0" xmlns:itunes="http://www.itunes.com/dtds/podcast-1.0.dtd">
     <channel>
       <title>My Research Podcast</title>
       <link>http://YOUR-SERVER:8090/</link>
       <description>Deep-dive episodes generated from my own research pipeline.</description>
       <language>en</language>
       <itunes:image href="http://YOUR-SERVER:8090/channel-artwork.png"/>
       <!-- items go here, newest FIRST -->
     </channel>
   </rss>
   ```

4. **Per episode**, copy the MP3 into the directory (permissions `644`) and prepend an item:

   ```xml
   <item>
     <title>Episode Title — Topic Name</title>
     <description>2-3 sentences on scope. Covers: theme 1, theme 2, theme 3.</description>
     <link>http://YOUR-SERVER:8090/topic-slug.mp3</link>
     <enclosure url="http://YOUR-SERVER:8090/topic-slug.mp3" length="FILE_BYTES" type="audio/mpeg"/>
     <guid isPermaLink="false">topic-slug-YYYY-MM-DD</guid>
     <pubDate>Fri, 04 Jul 2026 09:00:00 +0000</pubDate>
     <itunes:duration>00:23:41</itunes:duration>
     <itunes:image href="http://YOUR-SERVER:8090/topic-slug-artwork.png"/>
   </item>
   ```

5. **Subscribe** in your podcast app by adding the feed URL directly: `http://YOUR-SERVER:8090/rss.xml`.

## Hard-Won Pitfalls (each of these cost a debugging session)

- **pubDate MUST be UTC (`+0000`).** Some podcast apps silently skip items with non-UTC timezone offsets. Generate with `date -u '+%a, %d %b %Y %H:%M:%S +0000'`.
- **Never parse-then-serialize the feed with Python's `xml.etree.ElementTree`.** It rewrites `itunes:*` prefixes as `ns0:*` and drops unknown namespaces — apps then ignore duration/artwork and episodes vanish. Always rebuild the feed as a fresh string; even for a one-attribute fix, write the whole file.
- **Newest episodes go FIRST** — most apps treat the first `<item>` as latest.
- **GUIDs must be unique per episode** (`topic-slug-YYYY-MM-DD` works). Reusing a GUID makes apps treat a new episode as already-seen.
- **`enclosure length` is the file size in bytes** — get it with `stat --format='%s'` **on the server, after** copying. If you ever replace an MP3 with a new version, update the length too; it won't self-correct.
- **MP3 permissions must be 644 before/after copying** — a 600 file lands unreadable and the server returns 403 while everything else looks fine.
- **App caching is aggressive** — feeds are cached 15–60 min. Pull-to-refresh usually works; the nuclear option is removing and re-adding the feed URL. Verify server-side first: fetch the RSS URL in a browser on the same device — if the new episode is listed there, the problem is app cache, not your server.
- **Item-level `<itunes:image>`** — include one per item (even if it's the channel art URL); some apps display episodes inconsistently without it.
- **Serving check trio** when an episode won't appear: (1) files exist with right sizes on the server, (2) the served RSS matches the on-disk RSS (fetch and diff/hash), (3) `Content-Type` for the feed is `text/xml` or `application/xml` and returns `200`.

## Agent Integration

If you use this add-on, extend the skill's Phase 6: after re-encoding, copy the MP3 to the server (scp/rsync/whatever your setup allows), rebuild `rss.xml` with the new item prepended, verify the served feed, and report the feed URL to the user.
