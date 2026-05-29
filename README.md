# Kawaii Hangout Invitation

An invitation link that does not allow the user to click `Nope!`.

This is a single-file HTML prank invitation page for asking a friend/partner to hang out. The page uses a kawaii pastel pink design, a friendly success message, and a playful `Nope!` button that jumps to random visible positions when the user tries to click or hover near it.

## Features

- Single-file HTML page with embedded CSS and JavaScript
- Kawaii pastel UI with soft pink styling
- Friendly hangout wording, not romantic date wording
- `Yes!` button reveals a celebratory hangout message
- `Nope!` button moves away on hover, click, touch, focus, and nearby pointer movement
- Defensive coordinate clamping so the button stays visible
- Desktop escape field capped at `1440 x 733`
- Phone escape field capped at `360 x 412`
- No external build tools required

## How To Use

Open `invitation.html` directly in a browser.

The default hangout message is:

```text
Awesome! Let's hang out on Saturday, June 6 at 3:00 PM.
```

You can customize the date, time, and plan by editing these constants inside `invitation.html`:

```js
const hangoutDate = "Saturday, June 6";
const hangoutTime = "3:00 PM";
const hangoutPlan = "bubble tea and a walk";
```

## Project Structure

```text
.
|-- invitation.html
`-- README.md
```

## Notes

The page is intentionally self-contained. The `Nope!` button logic does not rely on an external CDN, so it should still work when opened as a local `file://` page.

## License

Use freely for personal and educational projects.
