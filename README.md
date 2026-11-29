# Reenaxi weds Yash

Digital wedding invitation for Reenaxi Bohra and Yash Singhvi, Saturday 5 December 2026, Jodhpur.

Live link: https://quantxaashish.github.io/reenaxi-ka-yash/

## How to update details

Everything lives in `index.html` (HTML, CSS and JS in one file). Search for the text you want to change.

- Events and times: the `#schedule` section. Also update the "Add to calendar" links.
- Invitation text and family lists: the `#families` section.
- Venue and map: the `#venue` section (the map links search for the venue name).
- Countdown target: `var target=new Date(...)` in the script.
- RSVP WhatsApp number: `wa.me/917728929428` in the script.
- Songs: the `tracks` list in the script, files are in `assets/`.
- Photos: replace files in `assets/` (`photo-NN.webp` full size, `photo-NN-thumb.webp` grid size).

After editing, commit and push to `main`. GitHub Pages republishes in about a minute.
