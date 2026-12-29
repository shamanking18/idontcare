# Public U.S. Zoom Classes

Open `index.html` in a browser or publish the repository with GitHub Pages.

Use the topic search to open public event-page results for U.S. classes. The search
is a link to Google, not a live feed; check the event page for current dates and
organizer-published access details. The site does not collect or search for direct
Zoom room links.

The community list refreshes `meetings.json` every 30 seconds. To publish an event
page for everyone, edit the JSON file:

```json
[
  {
    "name": "Example public online class",
    "url": "https://events.example.org/online-class"
  }
]
```

Visitors can use **Add a public event page** to save an event locally in their
current browser; those local entries are not shared with other visitors. Only add
event pages whose organizers publicly advertise the class.
