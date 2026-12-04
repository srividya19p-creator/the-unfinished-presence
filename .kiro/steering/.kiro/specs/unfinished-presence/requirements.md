# Requirements: The Unfinished Presence: Echoes of the Mark
1. **Ghost Entry Gate:** On load, display a floating ghostly apparition, the full title **"The Unfinished Presence: Echoes of the Mark"**, the exact greeting: *"Welcome, seeker...The forgotten await your presence."*, and a button to enter the chamber.
2. **Tarot Yes/No Oracle, Grim Reaper Lady & Reset:**
   - **Masked Hooded Reaper Artwork:** Display a dark, atmospheric SVG illustration of a masked and hooded lady in black and deep shadowy tones holding a scythe beside the tarot card stack.
   - **Require Question First:** Lock/disable card selection until the user types a non-empty question.
   - **Hidden Card Faces & Ghostly Hand:** Keep all cards completely face-down on hover—never reveal "YES" or "NO" until clicked. Show a small eerie ghostly white hand pointer when hovering over the unlocked deck.
   - **Reveal, History & Reset:** Clicking a card flips it to reveal a random **YES** or **NO** answer with the question below, logs up to 3 lines of previous readings, and includes a **Reset Cards** button that clears the current reading, question box, and 3-line history.
3. **24-Hour Pacific Time Analog Clock, Ghost Hands & Reset:**
   - **Two-Hand Clock with Cute Ghosts:** Render a 24-hour clock dial synced strictly to Pacific Time (`America/Los_Angeles`) with both an **hour hand** and a **minute hand**. Place cute mini ghost illustrations at the tips/edges of both clock hands, and a small ghost at the center pivot whose pupils/eyes look toward the current hour position whenever the hour changes.
   - **Flexible Time Input & Sorting:** Parse any natural time format (e.g., `2:30 PM`, `14:30`, `9am`, `23:15`) onto the 24-hour clock. Clicking a task marks it done, turns both its clock marker and list item **green**, and sorts completed tasks **below** unfinished tasks.
   - **Reset & 24-Hour Auto-Reset:** Include a **Reset Clock** button that clears all scheduled tasks immediately, in addition to automatically resetting every 24 hours at midnight Pacific Time.
