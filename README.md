# lecturetable
 A personalized LGU Timetable webapp for easy day management.

## Winter timings

The portal always returns the regular (summer) slots. During winter, `script.js` shifts each class
using the offsets in [`winter_timings.json`](winter_timings.json), based on the viewer's current date:

- `winterFrom` / `summerFrom` (`MM-DD`) - winter applies from `winterFrom` up to, but not including, `summerFrom`, every year.
- `groups[].slots[]` - each regular slot (`summer`) with the minutes to add to its start/end (`startOffset` / `endOffset`). `winter` is just the resulting time, for checking against the notice.
- Slots missing from the file are left unchanged (a console warning is logged); Saturday/Sunday are not shifted.

When a new winter notification arrives, update the offsets / dates in that file.
