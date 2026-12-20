# Meeting Reminder Generator

A free, single-page tool that turns a weekly meeting time into a ready-to-send reminder message (for WhatsApp, text or email) showing the meeting time in every city you choose.

1. Describe your meeting: day, time and home city.
2. Choose which cities to include. Times are worked out for each one and adjust automatically for daylight saving.
3. Add your videoconference link, meeting ID and passcode (and an optional extra note).
4. Copy the message or open it in WhatsApp.

Everything runs in the browser. Nothing you type is sent to a server. Your settings are remembered only in your own browser.

## Use it

Open the published page, or download `index.html` and open it in any web browser.

## Place data and license

The built-in list of cities, states and countries comes from the npm package
[`country-state-city`](https://www.npmjs.com/package/country-state-city) (GPL-3.0), and each place's time zone was worked out with
[`tz-lookup`](https://www.npmjs.com/package/tz-lookup) (CC0).

Because the page includes data from a GPL-3.0 package, this project is shared under the
[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html). The full license text is in the `LICENSE` file.

