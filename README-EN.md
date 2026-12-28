<img src="assets/the-plan-icon.png" width="96" align="right" alt="">

# The Plan

**Shooting schedules for film and TV on the Mac: free, open and automated.**
Breakdown sheets, stripboard, calendar, Day Out of Days and reports, with the heavy lifting done for you:
scripts read into scenes and elements (scanned PDFs too), conflicts found on their own, call sheets built
from the plan, script revisions compared scene by scene, weather, daylight and the nearest hospital for
every location.

*macOS 14 (Sonoma) or newer · Apple silicon Mac*

[Português](README.md) · [Español](README-ES.md) · [Version history](CHANGELOG.md)

![The Plan](assets/the-plan.png)

The Plan does a production's plan from start to finish: breakdown sheets with every scene's
elements, the stripboard with days and banners, the calendar, Day Out of Days, conflicts, call sheets
built from the plan, reports and strip design. It imports scripts (`.fdx`, PDF) and breakdowns (`.sex`). Everything runs on your Mac.

**What makes it different:**

- **Conflicts, found for you:** an actor booked on an unavailable day, minors at night, night followed by an early day, too many locations in one day, long waits between an actor's days, sheets left unscheduled. You set the limits.
- **Call sheets built from the plan:** scenes hour by hour, cast calls, contacts, sunrise and sunset, weather, the nearest hospital. Lay them out like bricks on a grid, start from a template, issue versions and see what changed since the last one.
- **Scripts read for you:** import a script in Final Draft or PDF, scanned pages too, and review the cast, props, vehicles and other elements it found in each scene. It learns your choices.
- **New drafts without redoing the work:** import a script revision and see, scene by scene, what was added, cut or changed before applying it.
- **The script always at hand:** every version imported is kept to read scene by scene, beside its sheet and shooting day, with the changes marked and the elements named that are missing from the sheet.
- **Locations and maps:** addresses, driving times from the base and the nearest emergency rooms for each location.
- **Weather and daylight:** sunrise and sunset for every shooting day, worked out on your Mac, and the forecast with rain warnings on the calendar.
- **Versions you can trust:** compare two versions in color, see two stripboards side by side, publish numbered versions to a folder for the crew, with automatic hourly and daily backups.
- **Several windows and plans:** any screen in its own window, for two displays, all showing the same plan; several plans open at once, each in its own window.
- **Made for paper and for screens:** reports in a light look for printing or a dark look for reading on a phone, with strip colors that follow the light of the scene.
- **Storyboard drawn on your Mac:** a frame for every shot, drawn from what the shot shows by a free model that runs on the Mac itself (downloaded once), with characters that keep the same face in every frame.
- **Build Plan:** a draft shooting plan from your priorities (location, cast, day/night) and how full a day may be, on a new stripboard to compare with yours.
- **Day Wrap:** what was shot each day and the real times, filled in from the call sheet so you type only what went otherwise, with the hours worked.
- **A site for the crew:** **File → Publish…** makes pages with the call sheets, the days and the PDFs, easy to read on a phone; put them online, sealed with a password, in your own free Cloudflare account if you like.
- **Equipment by Department** and a **watermark** on every PDF, with the production, the version and the date.
- **Three languages, one file:** English, Portuguese and Spanish, with a full manual inside the app. Switch language and the same plan follows.
- **Private by design:** no account. Your plan stays in a folder on your Mac and only leaves it if you publish a team site, sealed with a password; maps and weather only get the address or the coordinates you give.

**Download:** [version 2026.12.28-2 (.dmg)](https://github.com/guidelamuta/the-plan-releases/releases/download/v2026.12.28-2/the-plan-2026.12.28-2.dmg) · source code beside it, on the
[release page](https://github.com/guidelamuta/the-plan-releases/releases/latest).

**Install:** open the `.dmg` and drag **The Plan** to **Applications**. The first time, macOS blocks it because the app has
no paid Apple signature: go to **System Settings → Privacy & Security** and click **Open Anyway**.
macOS may also block the `.dmg` itself, before the app: allow both the same way.
Or, for the app, in Terminal: `xattr -dr com.apple.quarantine "/Applications/The Plan.app"`.

**Updates:** the app looks for a new version once a day and asks before installing (you can turn
it off in **The Plan → Settings…**).

**Manual:** in the app, under **Help → The Plan Manual**.

**Problems and ideas:** **Help → Report a Problem…** opens a new
[issue](https://github.com/guidelamuta/the-plan-releases/issues) with the versions filled in. Please don't
attach plans or scripts: they hold a production's private data.

**Support:** The Plan is and stays free, with nothing locked. If it helps you, you can
[buy me a coffee](https://buymeacoffee.com/guidelamuta).

---

The Plan © 2026 Guilherme Delamuta · free software under the GNU Affero General Public License,
version 3 ([LICENSE](LICENSE)); no warranty. Automatic updates use Sparkle (MIT licence);
drawing on the Mac uses Flux2Kit, swift-transformers, swift-huggingface, swift-jinja and Apple's Swift packages
(Apache-2.0), MLX, yyjson and EventSource (MIT), and the FLUX.2 [klein] 4B model (Apache-2.0).
The Plan is an independent program, not connected with or endorsed by the makers of other programs
whose file formats it reads.
