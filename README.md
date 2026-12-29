# Public Zoom Meetings

Open `index.html` in a browser or publish the repository with GitHub Pages.

The board refreshes `meetings.json` every 30 seconds and lets visitors search the
published list. Add only Zoom links that their organizers have explicitly shared
for public attendees. To publish a link for everyone, edit `meetings.json`:

```json
[
  {
    "name": "Example public meeting",
    "url": "https://zoom.us/j/123456789"
  }
]
```

Visitors can use **Add a public link** to save an invite in their current browser;
those local entries are not shared with other visitors. Zoom does not provide this
static page with a public directory of arbitrary open meetings, so it cannot
automatically discover unlisted meetings. **Start a Zoom meeting** opens Zoom's
meeting start page.
