# Sticky Notes

Floating GTK4 sticky notes with inline checkable tasks.

Each note is a free-form text area. Any line written in Markdown task syntax
renders as a live checkbox you can click to toggle:

```
- [ ] open task
- [x] done task
```

A note can freely mix prose and tasks; the header shows a progress counter
(done/total) when tasks exist. Notes auto-save and restore their content,
color, and size on the next launch.

## Features

- Mix prose and checkable tasks freely within a single note
- Progress counter shows completed tasks at a glance
- Six sticky-note colors, cycled per note
- Notes auto-save and restore content, color, and size
- Fully offline — no account, no network access

## Building and installing (Flatpak)

Requires `flatpak` and the sandboxed Flatpak Builder:

```bash
flatpak install flathub org.flatpak.Builder
```

Build, install locally, and run:

```bash
flatpak run org.flatpak.Builder --user --force-clean --install \
  build-dir io.github.jamesbrandon.StickyNotes.yaml
flatpak run io.github.jamesbrandon.StickyNotes
```

## Data location

Notes are stored as JSON in the XDG data directory:

- Outside a sandbox: `~/.local/share/sticky-notes/`
- Inside the Flatpak sandbox: `~/.var/app/io.github.jamesbrandon.StickyNotes/data/sticky-notes/`

## License

MIT — see [LICENSE](LICENSE).
