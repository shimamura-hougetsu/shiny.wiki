## Purpose
Enable skip, fast-forward, etc, operations on logos and ads.

## Algorithm
```
for UOMaskTable in AppInfoPlayList and all PlayItems:
    for fields in ["ChapterSearch", "TimeSearch", "SkipToNextPoint", "SkipToPrevPoint", "ForwardPlay", "BackwardPlay"]:
        flip the corresponding bit to 0
```