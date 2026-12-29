<h2 align="center">Networks, VPN and Linux servers, and the programs that run on them</h2>
<p align="center">I set them up, find out why they are slow, and write what does not exist yet.</p>
<p align="center"><a href="https://t.me/kotik3528"><img src="https://img.shields.io/badge/Telegram-write_to_me-2f81c7?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram @kotik3528"></a></p>

## What you can order

| Your problem | What you get |
|---|---|
| The office stops when the provider has an outage | A Linux gateway with two or three providers. It switches by itself and keeps a log of whose fault it was |
| The team works remotely and the VPN keeps dropping | Your own VPN server, apps set up for everyone, a config that survives strict networks |
| The server is slow or falls over, nobody knows why | The cause, the fix and a short report you can read |
| Everything lives on one machine and there is no backup | Backups that are checked, a move to a new server, updates that can be rolled back |
| You need a bot, an API or a small app | A working program with tests, Docker and instructions, like the two samples below |
| An Android device has to do something it was not made for | A custom image, a launcher, updates that cannot brick it |

Tell me the problem in your own words, no specification needed. I will say what can be done, how long it takes and what I would not do.

## What I have built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Koteika3528/connect"><img src="https://raw.githubusercontent.com/Koteika3528/connect/main/docs/cover.png" alt="Connect"></a>
<h3><a href="https://github.com/Koteika3528/connect">Connect</a></h3>
A VPN client for Windows, Android, TV and Linux. Joins several internet lines into one and gets through where the network cuts VPNs.<br><sub>Go, Kotlin, Compose, Xray-core</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Koteika3528/tv-box"><img src="https://raw.githubusercontent.com/Koteika3528/tv-box/main/docs/panel.jpg" alt="tv-box"></a>
<h3><a href="https://github.com/Koteika3528/tv-box">tv-box</a></h3>
Turns a cheap mini PC into an Android TV box. A broken update goes back by itself, the TV never stays black.<br><sub>Android, Java, Go, Linux boot</sub>
</td>
</tr>
<tr>
<td valign="top">
<h3><a href="https://github.com/Koteika3528/multiwan-gateway">multiwan-gateway</a></h3>
Several providers on one Linux box. On my own gateway it took downloads from 553 to about 940 Mbit/s, and with one line cut only 2–3 requests out of 70–82 were lost.<br><sub>nftables, policy routing, Bash, Python</sub>
</td>
<td valign="top">
<h3><a href="https://github.com/Koteika3528/lisya">Lisya</a></h3>
A little fox on the desktop who runs the computer when asked. Dangerous actions are stopped by code, not by the model.<br><sub>Python, PySide6, local and cloud LLMs</sub>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/Koteika3528/repair-desk"><img src="https://raw.githubusercontent.com/Koteika3528/repair-desk/main/docs/page.png" alt="repair-desk"></a>
<h3><a href="https://github.com/Koteika3528/repair-desk">repair-desk</a></h3>
Sample API with roles, and a page where you can try to break the rules. 93 tests.<br><sub>FastAPI, PostgreSQL, Docker</sub>
</td>
<td valign="top">
<a href="https://github.com/Koteika3528/booking-bot"><img src="https://raw.githubusercontent.com/Koteika3528/booking-bot/main/docs/dialog.png" alt="booking-bot"></a>
<h3><a href="https://github.com/Koteika3528/booking-bot">booking-bot</a></h3>
Sample Telegram bot: clients book a time, the owner runs everything in the same chat. 110 tests.<br><sub>aiogram, SQLite, Docker</sub>
</td>
</tr>
</table>

Also here: [Kotik's Messenger](https://github.com/Koteika3528/kotiks-messenger), a self-hosted chat where a video plays seconds after upload.

**On the bench now:** Android 15 for the Samsung Galaxy Tab S5e, a 2019 tablet whose official updates ended at Android 11.

## How I work

- **First the cause, then the fix.** I measure before and after, and you see the numbers.
- **There is a way back.** Changes on a live system start with a backup.
- **You are not tied to me.** The code, the access and the instructions stay with you.
- **I use AI tools** and say so. I test the result and answer for it.

English and Russian, in writing. Telegram [@kotik3528](https://t.me/kotik3528)
