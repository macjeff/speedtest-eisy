# Speed Test

NEW in 1.5: direct UD Mobile alerts and Alexa alerts (requires the [Alexa Devices plugin](https://github.com/macjeff/alexa-devices-eisy)). A failed test or a slow download can show on your phone and be said by an Echo, with no program to write. Both are off until you turn them on.

Speed Test measures your internet download speed, upload speed and ping from the eisy, keeps the history, and shows averages for today, this week, this month and by time of day.

![The Internet Speed screen on eisy](speedtest-screen.png)

## Your results are public
The test uses M-Lab (Measurement Lab), a research project. **M-Lab has approved the use of this with the EISY.** **M-Lab publishes every test**, including your internet (IP) address, your speeds and the time, in an open database that anyone can read. It cannot be taken back.

You must agree once before any test runs, because M-Lab requires apps to tell you this and get your permission. Read https://www.measurementlab.net/privacy/ and https://www.measurementlab.net/aup/ first.

## The limit: 4 tests a day at most
No more than 4 tests in one day, counting button presses and programs. **Tests per day (4 max)** can lower it (default 3). Failed tests count. The count starts over at midnight.

## First time
1. Install the plugin and open it. Two nodes appear: **Speed Test** (the plugin) and **Internet Speed** (the results). A notice on the plugin page explains the agreement.
2. On the Configuration page set **agree_to_publish** to **yes** and save. Without this no test runs.
3. Open **Internet Speed** and press **Run Speed Test**. In about 25 seconds Status goes back to Ready and the numbers fill in.

No account and no key are needed.

## Status
- **Ready**: fine
- **Testing**: a test is running
- **Needs Your OK**: set agree_to_publish to yes
- **Daily Limit Reached**: wait until after midnight
- **Too Many Tests**: M-Lab asked us to wait; try after Next Test Available Time
- **Test Failed**: check your internet and read the notice; try later

## What you see
- Status, Next Test Available Time, Tests Today
- Download, Upload, Ping: the latest test
- Today Avg: starts over at midnight
- Week Avg: starts over on Sunday
- Month Avg: starts over on the 1st
- Average Download, Average Upload, Average Ping: over your last history_size tests
- Morning, Afternoon, Evening, Night: average download and upload for tests run in that part of the day
- Tests Stored, Lowest Download

At least 248 results are kept (two months at 4 a day). A period with no test yet shows 0.

## Programs
- **Test on a schedule:** If: the times you want. Then: Wait a random time (up to 15 minutes), then send Run Speed Test to Internet Speed.
- **Slow internet alert:** If: Internet Speed Status is Ready And Download is less than 100. Then: send a notification.
- **Test failed:** If: Internet Speed Status is Test Failed. Then: send a notification.

The plugin never tests on its own.

## Restart Plugin
The Speed Test controller has a **Restart Plugin** button. It restarts this plugin only, and a program can press it.

## Phone alerts (UD Mobile)

Supports direct UD Mobile alerts, with no program to write: a failed speed test, and (if you set a limit) a slow download. Off until you turn them on.

1. On your phone, install the UD Mobile app, sign in to this eisy and allow notifications.
2. In this plugin's Configuration, add a custom parameter named `phone_alerts` with the value `yes`, and Save.
3. Optional: to alert one UD Mobile group only, add `alert_group` with the group's name exactly as UD Mobile shows it.
4. Optional: add `alert_slow_below` with a download speed in Mbps (for example `100`). One alert is sent when a test reads under it, and one when it is back above.
5. Optional: add `alert_skip` with `test` to skip the Test Failed alert.
6. Reload the eisy page, open the Speed Test controller node and press **Send Test Alert**.

## Alexa alerts

Supports Alexa alerts (requires the Alexa Devices plugin): your Echo or speaker group says the same alerts. Off until you turn them on.

1. Install **Alexa Devices**, version 2.2 or newer, from the eisy plugin store, and sign it in to Amazon. Page: https://github.com/macjeff/alexa-devices-eisy Forum: https://forum.universal-devices.com/topic/47873-alexa-devices-21-speaks-for-other-plugins/
2. In this plugin's Configuration, add `alexa_alerts` with the value `yes`, and Save.
3. Choose the Echo (optional): see **Pick which Echo speaks** below. Leave `alexa_device` empty and every Echo speaks.
4. Optional: `alexa_message` for your own wording, with {what} where the alert goes. Start it with `[announce]` for a chime.
5. Press **Send Test Alert**. The Echo says it within a few seconds.

- **alexa_device**: which Echo or speaker group speaks. Leave it empty and every Echo speaks. To use one, type its **name** (for example `Kitchen`) or its **number** (for example `5`). Capitals, spaces and apostrophes do not matter: `Jeffs office` finds Jeff's office. Names need Alexa Devices 2.2 or newer. See "Pick which Echo speaks" below for how to find the name and the number.

### Pick which Echo speaks

By default every Echo speaks. To use just one:

1. In eisy-ui, open the **Alexa Devices** plugin and click its **Announcements** node.
2. Press **Set Target**. The list shows every Echo and speaker group with its number, like **Kitchen (5)** or **Jeffs office (11)**. Do not choose one; just read it and close the list.
3. Open this plugin's **Configuration** page, add the setting **alexa_device**, and type the name (`Kitchen`) or the number (`5`). Press **Save**.
4. Press **Send Test Alert** on this plugin's controller node and listen. The Echo you picked should speak.

Good to know:
- A name or a number both work. Names are easier to read; numbers are shorter.
- If two Echos have similar names, type the whole name. A name that fits two Echos is refused, and the log says so.
- If the name matches no Echo, nothing is spoken and the log says "no Echo called ...". Check the spelling against the Set Target list.
- Speaker groups work too, so one group can reach many Echos.
- If you ever delete and reinstall Alexa Devices, names keep working, but numbers might change. Check the Set Target list again.
- To pick the Echo for one message only, start `alexa_message` with `[device Kitchen]` or `[device 5]`. Start it with `[announce]` for the announcement chime. You can use both: `[device Kitchen] [announce] Heads up. {what}`.

`alert_skip` applies to both. Alerts are extra notice only.

## Plugin notices

The messages this plugin shows on its own page about a problem (a failed test, no agreement yet and the like) can also alert you. Each is a separate setting, off until you add it: add a custom parameter named `Alert on plugin problem to UD Mobile` with the value `yes`, and/or one named `Alert on plugin problem to Alexa` with the value `yes`, then Save. Each problem is sent once, when it first appears.

## Things to know
- A test moves a lot of data (up to about 2 GB at 900 Mbps). Watch your data limit.
- Results measure the line from your eisy, so use a wired connection.
- One connection is used, so a very fast line may read lower than other speed tests.
- M-Lab can limit or change the service.

## Changelog

### 1.5.0 - 12/30/2026
- New: UD Mobile and Alexa alerts for a failed test and a slow download (`alert_slow_below`), the Echo chosen by name or number, and a Send Test Alert button.

### 0.5.3 - 12/17/2026
- First store release.
- Download, upload and ping, from a button or a program.
- Averages for today, this week, this month and by time of day.
