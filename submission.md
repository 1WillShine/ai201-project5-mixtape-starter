# Project 5 Submission — Will Shin

## AI Usage
I used Claude to help me read and understand the five service files quickly given time pressure. I pasted each file and asked it to identify what each function does and flag any suspicious logic. For each bug, Claude explained what the suspicious line was doing vs. what it should do — but I read each explanation and verified it against the code myself before making any change. Claude did not write the root cause analyses; those are my own understanding of what I confirmed in the code.

---

## Codebase Map

**Main files:**
- `app.py` — Flask app factory, initializes SQLAlchemy, registers blueprints
- `models.py` — 6 SQLAlchemy models: User, Song, Playlist, ListeningEvent, Notification, Rating. `playlist_entries` and `song_tags` are join tables with extra columns (position, tag_id).
- `routes/` — Thin route handlers. Each route parses input and delegates immediately to a service function. No business logic lives here.
- `services/` — All business logic. Five service files, one per domain.

**Data flow — user rates a song:**
`POST /songs/<id>/rate` → `routes/songs.py` → `notification_service.rate_song(user_id, song_id, score)` → saves a Rating row → (should) call `create_notification()` for the song's sharer.

**Pattern:** Every route is a thin wrapper. All logic and DB access is in services. Service functions raise `ValueError` for bad IDs and return dicts or model instances.

---

## Bug 1 — Listening streak resets incorrectly on Sundays

**How I reproduced it:** Checked the streak logic for a user whose `last_listened_at` was a Saturday. Simulating a listen on Sunday would hit `today.weekday() == 6` (Sunday = 6 in Python's weekday()), triggering the else branch and resetting the streak to 1 instead of incrementing it.

**How I found the root cause:** Went directly to `streak_service.py` → `update_listening_streak()`. The elif condition was `days_since_last == 1 and today.weekday() != 6`. The `!= 6` check is supposed to guard something but it's wrong — it excludes Sunday from ever incrementing a streak, treating it like a missed day.

**Root cause:** `today.weekday()` returns 6 for Sunday. The condition `today.weekday() != 6` evaluates to False every Sunday, so `days_since_last == 1 and False` is always False on Sundays. The streak falls through to the else branch and resets to 1, even when the user listened the previous day. The Sunday exclusion has no valid purpose — streaks should increment on any day if the user listened the day before.

**Fix:** Removed the `and today.weekday() != 6` clause entirely, leaving `elif days_since_last == 1:`. Checked the `days_since_last == 0` (same-day) and `else` (skip) branches — neither is affected by this change.

---

## Bug 2 — Last song in a playlist never shows up

**How I reproduced it:** Called `get_playlist_songs()` on a playlist with 3 songs. Only 2 returned. The third (last by position) was always absent.

**How I found the root cause:** The return statement in `playlist_service.get_playlist_songs()` was `return [song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice drops the last element of any Python list.

**Root cause:** `songs[:-1]` slices off the last song in the ordered results. The docstring says "returns all songs in the playlist" and the query correctly fetches all of them — but the slice silently discards the last one before returning. This is an off-by-one error introduced into the return statement.

**Fix:** Changed `songs[:-1]` to `songs`. No other code paths touch this slice. Verified the query itself was correct (ascending position order) and only the return line needed to change.

---

## Bug 3 — Same song appears twice in search results

**How I reproduced it:** Searched for a song that had multiple tags attached. It appeared once per tag in the results.

**How I found the root cause:** In `search_service.search_songs()`, the query does `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` before filtering. A song with 3 tags produces 3 join rows, so SQLAlchemy returns that Song object 3 times.

**Root cause:** The `outerjoin` on `song_tags` is unnecessary — the filter only checks `Song.title` and `Song.artist`, neither of which requires joining to tags. The join multiplies rows: one row per tag per song. Songs with no tags appear once (NULL join row), songs with N tags appear N times. The result is duplicate Song objects in the list.

**Fix:** Removed the `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` line entirely. The query now runs directly on the Song table with the ilike filters, which is all it needs. Tag data is loaded via the relationship in `song.to_dict()` without requiring a manual join here.

---

## git log screenshot
(see attached screenshot)
