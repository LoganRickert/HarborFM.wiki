# Episodes

Guides for creating and editing episodes and using the episode editor.

## Creating episodes

An **episode** belongs to a show and is built from a sequence of **segments** (recorded or uploaded clips, or inserts from your library).

### Who can create episodes

Only users with **manager** or **owner** role on the show can create new episodes. **View** and **editor** roles see the option disabled.

### Add a new episode

1. Open the **show** and go to the **Episodes** section (or episodes list).
2. Click **New episode** (or similar).
3. Enter at least the **title** (and optionally description, season/episode numbers, and other metadata).
4. Save or continue. You'll be taken to the **episode editor** or the episode list; open the episode to edit it.

### Next steps

- **[Episode editor overview](#episode-editor-overview)** - Build the episode from segments, trim, and render.
- **[Publishing and status](#publishing-and-status)** - Set draft/scheduled/published and publish to your feed.
- **[Segments](Segments.md)** - Recording, uploading, library inserts, and making the final episode.

## Episode editor overview

The **episode editor** is where you build an episode from a list of **segments**. You can reorder them, trim, split, remove silence, add transcripts, and then generate the final audio file.

### Main areas

- **Segment list** - The ordered list of segments that will be concatenated into the final episode. Each segment is either recorded for this episode, uploaded as a file, or inserted from your [library](Library.md).
- **Waveform** - Visual representation of the segment or full episode; used for trimming and positioning.
- **Actions per segment** - Record, upload, insert from library; trim start/end; split; remove silence; noise suppression; generate transcript; ask an LLM about the transcript (if enabled).

### Workflow

1. **Add segments** - Record new sections, upload audio, or insert from the library. See [Recording segments](Segments.md#recording-segments), [Uploading and library inserts](Segments.md#uploading-and-library-inserts).
2. **Reorder** - Drag segments to change order.
3. **Edit** - Trim, split, remove silence, or apply noise suppression as needed. See [Trim, split, and silence](Segments.md#trim-split-and-silence).
4. **Optional** - Generate transcripts (Whisper) and use LLM helpers for a segment. See [Transcripts and LLM](Segments.md#transcripts-and-llm).
5. **Make final episode** - Click **Make Final Episode** to render the concatenated audio. See [Making the final episode](Segments.md#making-the-final-episode).

The editor supports real-time collaboration: other users with access to the episode can see segment and render updates live.

### See also

- [Creating episodes](#creating-episodes)
- [Segments](Segments.md) - All segment-related tasks
- [Library](Library.md) - Reusable intros, bumpers, etc.

## Publishing and status

Episodes can have a **status** (e.g. draft, scheduled, published) that controls whether they appear in the public RSS feed and when.

### Episode status

- **Draft** - Not included in the public feed; visible only to you and collaborators in the app.
- **Scheduled** - Optionally set a publish date/time; the feed may include or exclude it until that time depending on instance behavior.
- **Published** - Included in the public RSS feed so subscribers and directories see the episode.

Use the episode's **Settings** or metadata section to set status and, if supported, schedule time.

If the show has **Show Scheduled Episodes** enabled (see [Podcasts: Show settings](Podcasts.md#show-settings-and-artwork)), scheduled or future-dated published episodes appear on the public feed and episode pages as **Premiering [date]** until the release time; audio and waveforms are not served until then.

### Publishing workflow

1. Build your episode in the [episode editor](#episode-editor-overview) and click **Make Final Episode** so the final audio file exists.
2. Set the episode **status** to published (or scheduled, if you use scheduling).
3. If you use **Podcast Delivery** (export), deploy from the show's delivery settings so the updated RSS and audio are pushed to S3, FTP, or your other targets. See [Export and delivery](Export-and-delivery.md).

Listeners see new episodes when they refresh the feed; if you use a CDN or external host, they may need to wait for cache or sync.

### See also

- [Episode editor overview](#episode-editor-overview)
- [Making the final episode](Segments.md#making-the-final-episode)
- [Export and delivery](Export-and-delivery.md)
- [Public feeds](Public-feeds-and-embed.md#public-feeds)
