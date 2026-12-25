# Jamali Madrasa Gallery — Admin Guide

The website gallery is built from the folders in this directory.
Each folder here is one event album on https://taherms.github.io/jmm/

## Add a new event

1. Create a folder named with the event date first, then the event name:
   `2026-01-04-moulana-ali-ni-tasbi`
   (date first keeps events sorted newest-first on the site)
2. Upload the event's photos and videos into that folder.
3. Commit the upload. The event appears on the website automatically —
   no code changes needed. Allow a minute for the site to refresh.

On github.com: open this `gallery/events` folder → **Add file** →
**Upload files** → drag the whole event folder in → **Commit changes**.
You need write access to this repository (ask Taher to add you as a
collaborator).

## Tips

- **Cover photo:** name one photo `cover.jpg` and it becomes the album
  cover. Otherwise the first photo is used.
- **Photos:** JPG, PNG, WebP. Please resize very large photos before
  uploading (about 1600px wide is plenty) so the site stays fast.
- **Videos:** MP4 works best in every browser. Keep each file under
  25 MB for web upload (short clips; trim or compress longer videos).
- **Order:** files show in name order — prefix with numbers
  (`01-...`, `02-...`) if the order matters.
- **Captions:** the file name becomes the caption
  (`children-reciting.jpg` → "Children Reciting").
- **Privacy:** this repository and the website are public. Only upload
  photos and videos the madrasa is comfortable sharing publicly.
- To remove a photo, video, or whole event, delete the file/folder here
  and commit; it disappears from the site automatically.
