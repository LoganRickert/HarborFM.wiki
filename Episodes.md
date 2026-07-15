# Episodes

Guides for creating and editing episodes and using the episode editor.

## Creating episodes

An **episode** belongs to a show and is built from a sequence of **segments** (recorded or uploaded clips, or inserts from your library).

### Who can create episodes

Only users with **manager** or **owner** role on the show can create new episodes. **View** and **editor** roles see the option disabled.

### Add a new episode

1. Open the **show** and go to the **Episodes** section.
2. Click **New episode**.
3. Enter at least the **title** (and optionally description, season/episode numbers, and other metadata).
4. Save or continue. Open the episode to edit it.

Episodes in the list are grouped into **Draft**, **Scheduled**, and **Published**. Closing major edit dialogs prompts if there are unsaved changes (Keep editing / Discard).

### Next steps

- **[Episode editor overview](#episode-editor-overview)** - Build the episode from segments, trim, and render.
- **[Publishing and status](#publishing-and-status)** - Set draft/scheduled/published and publish to your feed.
- **[Segments](Segments.md)** - Recording, uploading, library inserts, chapters/soundbites, and building the final episode.

## Episode editor overview

The **episode editor** is where you build an episode from a list of **segments**. You can reorder them, trim, split, remove silence, add transcripts, set chapters and soundbites, then generate the final audio file.

### Main areas

- **Segment list** - The ordered list of segments that will be concatenated into the final episode. Each segment is either recorded for this episode, uploaded as a file, or inserted from your [library](Library.md).
- **Waveform / segment editor** - Visual representation used for trimming, markers, and positioning. See [Segments](Segments.md).
- **Show Notes** - Collapsible panel for planning call topics: add topics with optional duration (5–30 min), mark items as discussed, drag to reorder, and choose whether guests can see notes (host only or share with guests). Collapsed by default. When shared, guests on a [group call](Group-calls.md) can open **See Show Notes**.
- **Final Episode box** - Collapsible publishing panel and action tiles for build, export, chapters, soundbites, transcript, and (when allowed) video. See [Publishing and status](#publishing-and-status).
- **More tab** - Episode Podcast 2.0 fields, cast assignment, delete episode (owner/admin), and related metadata. See [Podcasts: Podcast 2.0](Podcasts.md#podcast-20-and-page-customizations).

### Workflow

1. **Add segments** - Record new sections, upload audio, or insert from the library. See [Segments](Segments.md).
2. **Reorder** - Drag segments to change order.
3. **Edit** - Trim, split, remove silence, EQ, or apply noise suppression as needed.
4. **Optional** - Generate transcripts (Whisper), use LLM helpers, add chapter/soundbite markers, create a [poll](#polls).
5. **Build final episode** - Click **Build Final Episode** (label becomes **Final Episode** once audio exists). See [Making the final episode](Segments.md#making-the-final-episode).

The editor supports real-time collaboration: other users with access see segment, call, and render updates live.

### Cast

Assign **hosts** and **guests** from the show cast on the episode. Episode cast can appear on the public feed. See [Podcasts: Cast](Podcasts.md#cast-hosts-and-guests).

### Video generation

When the instance allows video generation (`ALLOW_VIDEO_GENERATION` and FFmpeg) and your account has **canGenerateVideo**, you can generate a video from final episode audio and a background image (episode artwork or optional uploaded video cover). Configure spectrum/waveform style, resolution (480p/720p/1080p), and orientation. Status updates via polling and the episode WebSocket. Download and playback are available on the public feed when generated.

### See also

- [Creating episodes](#creating-episodes)
- [Segments](Segments.md) - All segment-related tasks
- [Library](Library.md) - Reusable intros, bumpers, etc.
- [Group calls](Group-calls.md) - Remote guest recording and Show Notes for guests

## Polls

Create a **listener poll** per episode from the episode editor (Polls dialog): multiple choice, yes/no, and short answer. Settings include enable, start/end, require email, public results, and one-vote-per-IP. Votes persist across rebuilds.

On the [public episode page](Public-feeds-and-embed.md#episode-polls), listeners see a collapsible poll card. Creator results show counts for choice questions, plus paginated short answers and submitted emails (when email is required).

## Publishing and status

Episodes can have a **status** (draft, scheduled, published) that controls whether they appear in the public RSS feed and when.

### Episode status

- **Draft** - Not included in the public feed; visible only to you and collaborators in the app.
- **Scheduled** - Set a publish date/time; the episode is not live for listeners until that time (unless **Show Scheduled Episodes** is on; see below).
- **Published** - Included in the public RSS feed so subscribers and directories see the episode.

When changing status from draft/scheduled to published, `publish_at` is set to now if it was empty. **Publish** and **Scheduled** stay disabled in the publishing panel until a **final build** exists.

If the show has **Show Scheduled Episodes** enabled (see [Podcasts: Show settings](Podcasts.md#show-settings-and-artwork)), scheduled or future-dated published episodes appear on the public feed and episode pages as **Premiering [date]** until the release time; audio and waveforms are not served until then.

### Publishing workflow

1. Build your episode in the [episode editor](#episode-editor-overview) and click **Build Final Episode** so the final audio file exists.
2. Use the **Final Episode** publishing panel to set status to published (or scheduled).
3. If you use **Podcast Delivery** (export), deploy from the show's delivery settings so the updated RSS and audio are pushed to S3, FTP, or your other targets. See [Export and delivery](Export-and-delivery.md).

Listeners see new episodes when they refresh the feed; if you use a CDN or external host, they may need to wait for cache or sync.

### Delete episode

Owner/admin only: red **Delete Episode** at the bottom of the More tab. Confirm in the dialog; the episode is removed and you return to the episodes list.

### See also

- [Episode editor overview](#episode-editor-overview)
- [Making the final episode](Segments.md#making-the-final-episode)
- [Export and delivery](Export-and-delivery.md)
- [Public feeds](Public-feeds-and-embed.md#public-feeds)
