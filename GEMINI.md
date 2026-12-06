# Trailshot

<!-- Gerado de docs/fonte/documentar-um-fluxo.md (tools/docs.py): não edite aqui. -->

The trailshot MCP server takes screenshots and records the screen on Windows (it needs the Trailshot app from https://trailshot.app running). Call get_settings first to learn the limits the user set; use list_windows / list_monitors to find targets, capture for images (it can annotate, blur personal data and copy to the clipboard if allowed), annotate to mark up a saved image, find_elements for exact positions of buttons and fields, and record for MP4 or GIF.

## Document a flow with Trailshot

Trailshot's tools (`capture`, `annotate`, `record`, `list_windows`, `find_elements`, and the optional `desktop_*` actions) do the work. Follow these steps.

1. **Check the limits first.** Call `get_settings` once. It says where files are saved, whether the clipboard and agent actions are allowed, and whether each use is asked first. If the task needs something that is off, call `request_settings_change` with a short reason instead of working around it.
2. **Plan the steps** before capturing anything, and pick one folder for the set (the `folder` parameter of `capture`, e.g. `flow-signup`).
3. **For each step**, get the screen into the right state, then `capture` with that folder and a numbered name (`01-open-settings`, `02-fill-form`…). Prefer the window (`list_windows`) over the whole monitor: it works even when the window is covered and keeps other apps out of the image.
4. **Look at every image you get back** before moving on: the right screen, the relevant part visible and readable, no spinner, pop-up, tooltip or other window covering it, nothing cut off. If not, fix the state and capture again with the same name (it replaces the file).
5. **Mark what the reader should look at or click**: an arrow or box on the button or field, plus short text if it helps ("2. Click Save"). On window screenshots prefer `"element": "<button name>"` (see `find_elements`) over coordinates so the mark lands exactly on it; otherwise read positions from the image (`grid: true` adds numbered lines). If a mark is off, `annotate` again: it replaces the previous marks.
6. **Hide personal data** (names, e-mails, phone numbers, tokens, other people's messages) with a `blur` annotation, or `record`'s blur for GIFs and videos (by element name when recording a window, so it stays hidden when the page changes).
7. **For motion** (a drag, an animation, a hover state), `record` the window to a GIF or MP4 instead of a screenshot.
8. **Review the whole set** against the request: every step covered, in order, nothing missing. Say plainly what could not be captured and why.
9. Optionally write a `README.md` in that folder listing the images in order, each with a one-line caption. The `capture` result gives the folder path.

If agent actions are not allowed, drive the app with your other tools (browser, shell, computer use) and use Trailshot only to capture. The user can stop any action at any time; if they do, stop and ask.
