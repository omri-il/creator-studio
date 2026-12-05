# VSL publishing: how to run it

Moved unchanged from CLAUDE.md (2026-12-05). The load-bearing rules and the config split stay in CLAUDE.md.

## VSL publishing (Wistia → Event-Engine)

Render in Resolve, then either:

```
py -3.10 publish_vsl.py "E:\Video Projects\...sl.mp4" --pick
py -3.10 publish_vsl.py --latest --event 18
```

or open the **🎯 פרסום VSL** tile, pick the file, pick the event, Upload.

**Why Wistia and not YouTube:** a YouTube embed can no longer be stripped of its
chrome (`showinfo` removed 2018, `modestbranding` deprecated 2023), so it always
offers a "Watch on YouTube" exit off the sales page. Event-Engine's `vsl.py`
already parses Wistia links, so nothing was needed on that side but a way in.
