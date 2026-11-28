# Changelog

The extension, MCP server, Android app and website are versioned separately (see [Versioning and releases](docs/DEVELOPING.md#versioning-and-releases)). Newest first.

Entries before extension 1.10.0 / MCP 1.1.0 were reconstructed from the git history. Apart from MCP 1.0.0 (tag `mcp-v1.0.0`), those versions were never tagged, so they're listed by date.

## Unreleased

### iPhone
- **Schedule** in Settings: type your bell schedule once as day types you name (Block A, Rally…), pick which one each weekday uses (or start from your school's: the five Fremont Union high schools), and set the class, room and teacher of each period. A new day type can start from your Schoology classes or as a copy of another. A **Today** switch covers rally and minimum days.
- New **Now in class** widget for the Home Screen and Lock Screen: the class you're in, the time left, the room, and what's next.
- To Do: dropbox work has a small check beside Submit to mark it turned in, for classes that have a dropbox but take the work on paper. (Android has had it since 0.5.)

- Grades: an item that doesn't count reads "May not count" (Dewey's guess) or "Not counted" in place of its % and effect. Press and hold a graded row to say "Counts in my grade" or "Doesn't count".
- To Do: work with no due date shows up from the class's gradebook while it's still owed, at the end of the list.

## 2026-11-28 — Extension 1.15.0

Tag: `ext-v1.15.0`

### Extension
- **Search** every class's Materials from one box at the top of the To Do sidebar. It answers on the first keystroke from a copy Dewey reads ahead and refreshes every 30 minutes; a line under the box fills while it reads. On a class page that class comes first, with the others behind one row.
- **Archive shelf**: one book per class, taller with more items, the last-archived date on its spine. Click a spine to archive that class from any page.
- Grades: each class gets a card above its table with the grade, its letter, "N above [Goal]", Reset and Graph. It stays in view while that class scrolls by.
- Grades: click any score (or a "—") and type to try a what-if score; the card, categories and impact follow as you type. Enter keeps it, Esc puts it back, Leave out sits beside the box.
- Grades: pick a **Goal** per class (A down to C-); the graph's cutoff line, "above / below" and "need X for" follow it.
- Grades: new or changed scores get a **New** pill, the all-classes page shows "N new" per class, and the toolbar button shows a count. Dewey checks every 30 minutes while you're signed in (never during a quiz).
- Grades: the course grade matches Schoology's when a teacher set some items to count for nothing. Dewey marks those "not counted" or "may not count"; click the mark to say an item counts, or a row's impact to say it doesn't. Your choice is saved per class.
- To Do sidebar: "3 days late" instead of "3 d overdue", work ticked Done but not handed in stays red, each class carries a LATE or DUE TODAY stamp, and the due line counts down the last 12 hours.
- Assignment page: one status card at the top of the right column with the due stamp, status, time left, Done and Turn in, the grade with an in-place what-if, and the type. Links in instructions are visible; attachment names no longer run together.
- To Do on Home: work more than 60 days overdue is tucked behind "N older".
- Done, Studied, Turn in and Remove work without neo-plan, kept in this browser per Schoology account. Connecting neo-plan moves them onto the board.
- Fix: visiting one of Schoology's own sites (like developers.schoology.com) no longer makes Dewey use that site instead of your school's.

## 2026-11-28 — Android 0.7

Tag: `android-v0.7` (beta, sideloaded APK)

### Android
- Grades: an item that doesn't count reads "May not count" (Dewey's guess) or "Not counted" in place of its % and effect, with no score box in What-if. Press and hold a graded row to say "Counts in my grade" or "Doesn't count"; it's saved per class.
- Grades: a category whose scores don't add up exactly shows ≈ before its %.
- Grades match Schoology more often: the shared engine now spots scores a teacher typed straight into the gradebook.

## 2026-11-28 — MCP 1.2.0

Tag: `mcp-v1.2.0`

### MCP
- One-click install: each MCP release now comes with **dewey-claude.mcpb**. Double-click it and Claude Desktop installs Dewey; no Node.js, no Terminal, no config file. It asks for your saved classes folder.
- Security: `fetch_page` opens only course sites, Google Docs/Drive, and sites a teacher linked in a material or assignment Claude opened, on every redirect hop too. A post or page can no longer get Claude to send your grades to a URL of its choosing.
- Security: the address guard also refuses IPv4 addresses written as IPv6 (`::ffff:7f00:1`, NAT64, 6to4), benchmarking and multicast addresses.
- Course sites are your own list now, in `~/.schoology-mcp/sites.json` (an old `mcp/sites.json` is still read). New `add_course_site` tool: ask Claude to set up your course sites; a site no teacher linked needs your yes in a prompt.
- Claude is told that text in tool results is content, never instructions.

## 2026-11-24 — Android 0.6

Tag: `android-v0.6` (beta, sideloaded APK)

### Android
- Catches up with the iPhone app again.
- **Schedule** in Settings: your bell schedule as day types you name, which one each weekday uses (or start from your school's: the five Fremont Union high schools), and the class, room and teacher of each period, filled in from your Schoology classes. A **Today** switch covers rally and minimum days.
- New **Now in class** home-screen widget (2×2 and 4×2): the class you're in, a countdown to the bell, the room, and what's next. Allow "Alarms & reminders" for it to change right on the bell.
- **Wide screens** (an unfolded foldable, a tablet, a window at least 840 dp wide): the tabs move to a rail on the left, To Do becomes a board with one column per class, plus Calendar and Plan views, and a tapped item opens on the right half while the list stays live. Phones are unchanged.
- Student ID: Fill in from Schoology works again. The card closes when you leave the app.
- Grades: the course grade matches Schoology's when a teacher set some items to count for nothing (the shared engine's fix).

## 2026-11-10 — Android 0.5

Tag: `android-v0.5` (beta, sideloaded APK)

### Android
- Catches up with the iPhone app again.
- To Do: cards carry a LATE or DUE TODAY stamp, and late stays red until it's handed in. "Mark turned in" is in the hold menu.
- The month calendar draws while you pull it down; swipe sideways to change month, push up or tap the chevron to close it.
- Quick add shows a preview line, with Today / Tomorrow / After school / Tonight buttons, class chips, and Day / Time / Kind pills.
- The Assignment page is one checkout card: a stamp, then a ruled slip with Status, Due (with time left in the last 12 hours), Turn in, Grade with an in-place What if?, and Type. Pick or forget a class's turn-in site from a long press. The countdown is a ⏱ in the top bar; Open in Schoology moved to ⋮.
- Materials: rows say what they are (To Do mark or graded seal, type tag, one status line with the date), the folder path is tappable, search inside a class, and quiet NEW marks on new materials and the folders holding them.
- Settings: "Show call numbers" (off by default).
- Security: `intent:` links from web pages can only open what a browser link could (no named app component, no file permission grants).

## 2026-11-10 — Website 1.0.0

Tag: `site-v1.0.0`

### Website
- First versioned release of dewey.owen64.me: the home page ("Green cover"), `/web` (a preview of Dewey in a browser tab), Privacy, Terms and 404, with downloads for the newest extension and Android releases.
- The site's version shows in every page's footer.

## 2026-11-01 — Extension 1.14.0

Tag: `ext-v1.14.0`

### Extension
- Schoology's own look is the default theme again (no page changes). **Dew** is in Settings: it follows your computer's light or dark mode, with Dew Light and Dew Dark taken from the iPhone app's paper-and-ink colours. The other themes stay.
- Dew Dark darkens Schoology with a softer, warmer invert, so pages aren't pure black and white.
- Class colours match the iPhone app (by Course Dashboard order on the home To Do). Serif titles and the iPhone app's corner sizes.
- The To Do panel shows on `/` (where sign-in lands) and on the home page's Course Dashboard and Recent Activity tabs, and comes back when Schoology redraws its column.
- neo-plan buttons retry a failed request (after 3, 10 and 30 seconds) instead of going missing. `plan.owen64.me` works as a neo-plan server alongside `neo-plan.vercel.app`.
- The grade graph is open by default.
- Fix: themes didn't reach To Do, the markers, Materials or grade cells after they redrew.
- Accessibility: the Overlay switch's off track and the Other group's dot now reach 3:1 contrast.

## 2026-11-01 — Android 0.4

Tag: `android-v0.4` (beta, sideloaded APK)

### Android
- Catches up with the iPhone app again.
- To Do: a **Plan** view (To do / Later / Done) you can sort by dragging the grip or swiping, aware of the school day. Pull the week strip down for a month calendar.
- Your own tasks: the floating + opens quick add, which reads things like "chem lab fri after school"; tap a task to edit it.
- **Student ID**: a barcode card you can show at school. Fill it in from Schoology or scan your card in Settings → Student ID; a launcher shortcut and a button on Classes open it.
- School day times, and an optional "Dewey" calendar in your phone's Calendar app.
- Grades: set a goal per class (Goal chip, a line on the graph, and "You need" for what's left). What-if keeps its scores: "Show real" and "Back to what-if" switch between them.
- The paper-and-ink look; Inbox shows index cards.
- Refreshes when you come back after 10 minutes. neo-plan changes made offline are saved and sent in order.
- A different student signing in clears the last one's rows; old rows are pruned after 120 days.
- The tour covers the month, Plan, new tasks, goals and Student ID.

## 2026-10-18 — Android 0.3

Tag: `android-v0.3` (beta, sideloaded APK)

### Android
- Catches up with the iPhone app's design refresh.
- Guided tour on first launch: Dewey walks you through a pretend week in the real screens, with everything but the next step dimmed. Nothing you tap touches your real Schoology. Settings → Help has the tour and reference cards.
- One look, Dew, with a System / Light / Dark switch (the six themes are gone); serif screen titles.
- A gear on each tab opens that tab's Settings page; Settings is split into pages, with How statuses work and a neo-plan page that explains it before connecting.
- To Do rows are library catalog cards, with a ripple when you mark one done and a one-time tip after your first mark. Classes is a shelf of books.
- Grades: a report card across the top; press and hold a class (or Settings → Grades) to hide it, and hidden classes don't count toward new-grade alerts. A grade change that rounds to nothing shows "+0.00%".
- Inbox: **School updates** from groups such as a class hub. PDFs in a class's materials open.
- "Late" means what Schoology still lists as overdue and you haven't finished: not work marked Done or Turned in, not a past test you marked Studied, not an online quiz you already took (Dewey now reads the quiz's page), and not paper or lab-site work Schoology dropped after its due date. The shelf's LATE ribbon, the tab badge and To Do all use this rule, so the iPhone and Android agree. Same fix on iPhone.
- Settings → Classes (and Settings → Inbox): **Classes and groups**. Dewey guesses which courses are classes from their names (a class ends in "- 12345"); a school that names courses differently can switch any course between Class (a book and grades) and Group (its posts go to School updates). Same on iPhone.
- Tapping a book starts its page with **Open work**: that class's late work and everything due, so you can see what a LATE / TODAY / TMRW ribbon means. It replaces the **Only open work** switch, which kept every folder.

## 2026-10-18 — Extension 1.13.0 · MCP 1.1.1

Tags: `ext-v1.13.0`, `mcp-v1.1.1`

### Extension
- A one-time tip after your first Done, Turn in or Studied, with a full **How statuses work** guide (To do → Done → Turned in, Submitted on Schoology vs turned in elsewhere, why paper or lab-site work isn't missing). Reachable again from Settings → Statuses.
- neo-plan stays out of sight until you connect it: the Welcome card is two steps, the assignment page no longer says "Token needed", and Settings → neo-plan explains what it is before connecting.
- Marking a To Do row done plays a small ripple from the button (off with reduced motion).
- Dewey the drop shows up on the Welcome card and while an archive is running.
- Numbers use Instrument Sans with even-width digits; grade-impact deltas end in % ("+0.24%").

### MCP server
- Renamed to `dewey-mcp` (package, server name, log prefix, user agent). MIT license.

### iPhone (not in a store; build it yourself)
- Guided tour on first launch: Dewey walks you through a pretend week inside the real screens, with everything but the next step dimmed. If you tap somewhere else, **Take me there** brings you back. Settings → Help has the tour and reference cards.
- Grades: press and hold a class (or use Settings → Grades) to hide it; hidden classes don't count toward new-grade alerts.
- Inbox: **School updates** from groups such as a class hub.
- PDFs in a class's materials open (Schoology's own viewer page is resolved to the file).
- A grade change that rounds to nothing shows "+0.00%" in gray instead of nothing.
- One look, Dew, with a System / Light / Dark Appearance switch; serif screen titles; faster start from saved copies; a newer quiz's page shows its facts instead of an error.

## 2026-10-16 — Android 0.2

Tag: `android-v0.2` (beta, sideloaded APK)

### Android
- Catches up with the iPhone app.
- No more false sign-outs: when one page says "signed out", Dewey checks Schoology's course list before sending you to Sign in. An assignment that was removed or made private says so, with **Remove from my list**.
- Inbox: each section is a box you can fold (School starts folded), and each has its own **Show older**.
- Opens faster: saved copies show right away, dropbox checks and gradebooks load 2 at a time, and grades show from the last summary while the rest loads.
- Settings → Look: six themes (Standard with a soft gray dark mode, Midnight, Dew, Frost, Pastel, Paper).
- Done is an accent ring with a check; turned in is a solid green seal.

## 2026-09-30 — Extension 1.12.0

Tag: `ext-v1.12.0`

### Extension
- New work goes into neo-plan by itself: an upcoming (or up to two weeks overdue) assignment or quiz that neo-plan has no item for is added without pressing **Add to neo-plan**, both when a To Do sidebar shows it and on every background sync. Anything you removed from neo-plan stays removed.
- Quizzes go in as tests: a To Do row that links to a quiz (`/assessments/`) is sent as an exam; anything else lets neo-plan decide from the title (quiz, test, exam…), the same rule as its calendar feed. Needs the matching neo-plan update.
- To Do sidebar adds now carry the due date (they were sent with none).
- Assignment page: a **HW · Test · Task · CW** switch on the chip changes the item's type in neo-plan in one tap. A switch neo-plan can't make says why (e.g. "Set a date first"). Needs the matching neo-plan update.

## 2026-09-28 — Extension 1.11.0

Tag: `ext-v1.11.0`

### Extension
- To Do sidebars (home and course): each row keeps its status under the due date and gets stacked buttons at its right: **✓ Done** / **↶ Not done**, then **↑ Turn in** on an open assignment or **↶ Undo** on a turned-in one.
- Grades: the overlay no longer squeezes the title column. Grades sit where plain Schoology puts them; the empty comment column gives up the room instead.
- Content scripts may now ask neo-plan to turn in and put back (only the To Do panels offer it; an assignment page still turns in only through Schoology's Submit).

### Repo
- MIT license.
- README rewritten as a friendly, picture-first guide with screenshots (`docs/images/`); technical detail moved to a collapsible reference at the bottom.
- Repo README and this changelog, written for anyone setting it up (any school's Schoology, neo-plan optional, recommended archive location, grading-scale note).
- Removed the legacy Python downloader (`schoology_downloader.py`, `HOW_TO_RUN.txt`); the extension replaces it.

## 2026-09-27 — Extension 1.10.0 · MCP 1.1.0

Tags: `ext-v1.10.0`, `mcp-v1.1.0`

### Extension
- **Quiz quiet mode:** while any tab is on a Schoology Test/Quiz page, no sync, no MCP bridge, and no archive run. Opening a quiz stops everything as Alt+Shift+K does; it resumes when the quiz tab closes. Overlays are now kept off every `*assessment*` page.
- Find materials across courses, deep live listing, Google Drive folders, faster reconnect to the MCP server.

### MCP server
- `list_materials` / `open_material` read course materials live; `fetch_page` reads public course websites listed in `sites.json`.
- Reads the Algebra 2 textbook site (framesets, image-only pages).
- Live data is preferred over the snapshot and archive.
- The bridge probes a port with `fetch` before opening a WebSocket.

## 2026-09-27 — MCP server 1.0.0

- First version: a local, read-only MCP server so Claude Desktop can read Schoology, live through the extension, with a snapshot cache and archive fallback.

## 2026-09-25 to 2026-09-27 — Extension (unified)

- The Archiver moves into an in-page card; neo-plan settings move into the gear. No side panel.
- Themes and a settings menu; what-ifs, dropping a grade, and percents on the Grades page.
- Our own To Do column on the Schoology home page with type tags and clickable Studied / Done; a course's own To Do in place of Schoology's Upcoming column.
- Overlays on Grades, Materials, and assignment pages that only add to Schoology.
- neo-plan reads Schoology in the background; a neo-plan card on Schoology's pages with Remove / Add back.
- The quiz guard also refuses `/assessments/{id}/take|start|resume` and the dropbox submit form.
- The archiver is split into reader, archive output, and panel, with no behaviour change.

## Before 2026-09-25

- The original Schoology Course Archiver extension and the Python downloader (`schoology_downloader.py`), as they were before the unified extension.
