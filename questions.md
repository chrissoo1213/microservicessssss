# GameHub — Understanding the system

10 questions to test your understanding of the data flow and architecture.
Work through them in order: read the code first, then run the app, then try to break things.

---

## How to investigate

You will need three things:

**1. Read the source code**
Start with `models.py` (the schema), then `seed.py` (the data), then `app.py` (the logic).
Many questions are answered entirely by reading carefully.

**2. Run the app and interact with it**
Use the UI at `http://localhost:5000` or send requests with curl or Postman.
Observe what actually happens — don't just reason about it.

```bash
# Example: log an activity for nova (id=1) on Hollow Knight (id=1)
curl -X POST http://localhost:5000/activities \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "game_id": 1, "action": "started"}'
```

**3. Query the database directly**
Open `gamehub.db` with a SQLite tool and inspect the actual rows.

```bash
sqlite3 gamehub.db
.tables
SELECT COUNT(*) FROM notifications;
SELECT * FROM notifications WHERE user_id = 1;
```

Or use a GUI: **DB Browser for SQLite** (free, recommended).

---

## Suggested approach

| Phase | Questions | What you are doing |
|-------|-----------|-------------------|
| Read first | 1, 4, 8, 10 | Understand the code before touching anything |
| Then run it | 3, 6, 9    | Observe actual behaviour                     |
| Then break it | 2, 5, 7  | Try things, hit walls, reason about why      |

---

## Questions

**1.** When a user logs a new activity, how many database tables are written to?
List them and explain why each one is affected.
Two tables are written to: activities and notifications.
activities stores the new activity, and notifications stores a notification for each friend of the user.
---

**2.** You call `DELETE FROM users WHERE id = 3` directly in SQLite.
What happens, and why? What would you need to do instead?

The delete fails because of foreign key constraints.
Other tables like activities, friends, notifications, and user_games still reference that user, so those rows must be deleted first.
---

**3.** User `nova` changes her username to `nova_2`.
She then checks her friends' notification feeds.
What do they see — the old name or the new one? Why?

They see the old name.
The notification message is stored as plain text when it is created, so changing the username later does not update old notifications.
---

**4.** Trace the full journey of a `POST /activities` request.
Starting from the HTTP call, list every operation that happens before the response is returned.

The request reaches the Flask route, inserts a new activity into the database, fetches the user and game info, gets the friend list, creates notifications for each friend, commits the changes, and returns the activity as JSON.
---

**5.** `pixel_queen` opts out of activity tracking.
A teammate adds an `opted_out` boolean column to the `users` table and updates the `POST /activities` API route to check it.
Is the feature fully implemented? What did they miss?

No, it is not fully implemented.
They only updated the API route, but the web UI route /view/activities still allows activities to be created.
---

**6.** How many rows are created in the database when `nova` logs one activity, given the current seed data?
Show your working.

nova has 3 friends: alex_g, maya_r, and pixel_queen.
So 1 row is added to activities and 3 rows are added to notifications, making 4 rows total.
---

**7.** You need to delete `maya_r`.
In what order must you delete rows across the tables, and why does the order matter?

First delete notifications, then activities, then user_games, then friendships, and finally the user row.
The order matters because foreign keys prevent deleting parent rows before dependent rows.
---

**8.** The `notifications` table has a foreign key pointing to `activities`.
What happens if you try to delete an activity that has notifications attached to it?

The delete fails with a foreign key constraint error.
SQLite blocks deleting the activity because notifications still reference it.
---

**9.** A bug is found in the game catalog — wrong genre for one game.
You fix it and restart the app to ship the change.
What else just went down, and for how long?

The entire app goes down during the restart.
Users, activities, notifications, and all routes are unavailable until the Flask app starts again.
---

**10.** A teammate says: *"let's just move the notification logic into its own function in `app.py`"*.
Does that solve the problem described in Task 4?
What is the actual architectural issue?

No, it does not solve the problem.
The real issue is tight coupling because activity creation and notification creation are directly connected inside the same application flow.