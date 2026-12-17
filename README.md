# Speed Test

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

## Things to know
- A test moves a lot of data (up to about 2 GB at 900 Mbps). Watch your data limit.
- Results measure the line from your eisy, so use a wired connection.
- One connection is used, so a very fast line may read lower than other speed tests.
- M-Lab can limit or change the service.

## Changelog

### 0.5.3 - 12/17/2026
- First store release.
- Download, upload and ping, from a button or a program.
- Averages for today, this week, this month and by time of day.
