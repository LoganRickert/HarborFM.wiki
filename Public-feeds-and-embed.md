# Public feeds and embed

When **public feeds** are enabled by the instance admin, your podcast and episodes can have public pages and an RSS feed. You can also embed a single episode player on another site.

## Public feeds

If the instance admin has **enabled public feeds**, your podcast's RSS feed and episode pages are visible to anyone with the link. Listeners can subscribe in podcast apps and visit public show/episode pages in the browser.

### Feed URLs

- **Feed home** - List or discovery of public podcasts (URL depends on instance; e.g. `/feed` or root).
- **Podcast feed** - RSS feed for a single show. Typically of the form `https://your-host/feed/{podcast-slug}` or similar; check the show's **Settings** or public link section for the exact URL.
- **Episode page** - Public page for a single episode (play and show notes). URL usually includes podcast and episode slugs.

Your show settings may display the **RSS feed URL** to share with listeners and to submit to directories (Apple Podcasts, Spotify, etc.). If you use **Podcast Delivery** to push to S3 or another host, use the **public base URL** you configured so the feed and enclosures point to your CDN or bucket.

### Subscriber tokens (private feeds)

Some instances support **subscriber tokens** so you can give each subscriber a unique feed URL. That allows per-subscriber analytics or gated content. Check the show or episode UI for "subscriber" or "private feed" options; the main [README](../blob/main/README.md) mentions `SUBSCRIBER_TOKEN_PREFIX` and related behavior.

### Custom domain

When the podcast uses a **custom domain** (link or managed domain), the HarborFM header (name and logo) is hidden on podcast and episode feed pages viewed on that custom domain.

### See also

- [Export and delivery](Export-and-delivery.md) - Deploy feed and audio to a remote host
- [Embedding the player](#embedding-the-player)
- [Admin: Global settings](Admin-and-settings.md#global-settings) - Enable/disable public feeds

## Reviews

Podcast and episode **reviews** let listeners submit ratings and comments (name, email, rating, body). Submission is public; the show can optionally require **CAPTCHA** and restrict reviews to **subscribers only** (configured in [Edit Podcast Details](Podcasts.md#show-settings-and-artwork)). After submitting, the author may receive a verification email with links to **verify** or **delete** their review. The public list can filter by verified/approved status; visitors can delete their own review, and admins or managers/owners can delete or hide others. In the admin or show UI, managers and owners can list, **approve**, and **hide** reviews. If the instance has it enabled, an optional **LLM spam check** runs on new reviews.

## Embedding the player

When public feeds are enabled, you can embed a **single episode player** on another website using an iframe.

### Embed URLs

- **Main host** - `https://your-harborfm.example/embed/{podcast-slug}/{episode-slug}`
- **Custom domain** - If your podcast uses a custom domain (e.g. `podcast.example.com`), you may use: `https://podcast.example.com/embed/{episode-slug}` (one segment; see main [README](../blob/main/README.md) "Embed" for exact rules).

If a visitor opens the embed URL **directly** in the browser (not in an iframe), they are usually redirected to the full episode page.

### Resizing the iframe to content

The embed page can send its content height to the parent window so you can avoid a fixed iframe height and double scrollbars. In your page that contains the iframe, listen for messages and set the iframe height:

```javascript
window.addEventListener('message', function (e) {
  if (e.data?.type === 'harborfm-embed-height' && typeof e.data.height === 'number') {
    document.getElementById('your-embed-iframe').style.height = e.data.height + 'px';
  }
});
```

In production, check `e.origin` against your HarborFM origin if you want to allow only your embed host to resize the iframe.

### See also

- [Public feeds](#public-feeds)
- Main [README](../blob/main/README.md) - Embed section
