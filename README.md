<img src="screenshots/icon.png" alt="BamPI icon" width="96">

# BamPI

**English** · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

BamPI controls several Bambu Lab printers from one place, over your own network. A small server runs on a Raspberry Pi. You work with it from a Windows computer or an Android phone.

The printers work in LAN Only mode with Developer Mode on. BamPI does not use the Bambu Lab cloud.

BamPI is an independent program. It is not made, approved or supported by Bambu Lab.

**Download:** [Windows (BamPI-Setup.exe)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI-Setup.exe) · [Android (BamPI.apk)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI.apk)

![Printers page](screenshots/en/printers.png)

> The screenshots show the built-in demo. The printers, files, drives and people in them are invented, and the camera shows a test picture.

## Contents

- [What you need](#what-you-need)
- [Printers](#printers)
- [Camera](#camera)
- [Files](#files)
- [Starting a print](#starting-a-print)
- [Queue](#queue)
- [Orders and cost](#orders-and-cost)
- [Statistics](#statistics)
- [Print history](#print-history)
- [Power](#power)
- [Maintenance](#maintenance)
- [Storage](#storage)
- [Adding a printer](#adding-a-printer)
- [Settings](#settings)
- [Android app](#android-app)
- [Installation](#installation)
- [What has been tested](#what-has-been-tested)
- [Responsibility](#responsibility)
- [Limits](#limits)
- [Privacy](#privacy)
- [Support](#support)
- [Licence](#licence)

## What you need

- A Raspberry Pi 3, 4 or 5 and an SD card of 16 GB or more.
- A 64-bit Windows computer, to prepare the card and run the program.
- Bambu Lab printers in the same network, with LAN Only and Developer Mode turned on.
- A USB drive for the Raspberry Pi is recommended for print files. Without one, 4 GB on the SD card is used.
- Files sliced in Bambu Studio and exported as `.gcode.3mf`.

BamPI knows these models: X1, X1 Carbon, X1E, P1P, P1S, P2S, A1, A1 mini, H2D, H2D Pro, H2S, H2C and X2D. See [What has been tested](#what-has-been-tested).

## Printers

The first page shows a card for every printer. The card has:

- the state: printing, paused, free or a problem;
- progress in percent, time left and the current layer;
- the file name and the person who started the print;
- nozzle, bed and chamber temperatures, if the printer reports them;
- the filament in each AMS slot or on the external spool, with its colour;
- estimated power use;
- a photo from the printer's camera.

You can pause, resume and stop a print from the card. When a print is finished, take the part off and press **Bed cleared**. Until then the queue does not send anything new to that printer.

Filters above the cards show only the printers that are printing, free, have a problem or have an AMS that is not full. Each printer also has a log of what the server did and what the printer answered.

<img src="screenshots/en/printer-card.png" alt="Printer card" width="360">

## Camera

The card shows a photo of the bed, which you can refresh. Press **Live** to watch video in the same place.

Several cameras can be live at once: by default 2 on a Raspberry Pi 3 and 4 on newer models. You can change this in the settings. On the X1, P2, H2 and X2 series, LAN liveview must be turned on in the printer.

<img src="screenshots/en/camera.png" alt="Live camera" width="360">

## Files

Print files are stored on the Raspberry Pi. You can:

- drag `.gcode.3mf` files into the window or choose them;
- send files from Windows Explorer: right click, **Send to**, **BamPI**;
- make folders, rename them and move files between them;
- see the picture, printer model, nozzle size, filament, print time and weight of each file.

![Files page](screenshots/en/files.png)

## Starting a print

For each file you choose:

- a certain printer, or any free printer of the right model;
- the number of copies;
- whether to use the AMS;
- an order, if the parts belong to one;
- when to start: add to the queue, print now or set a date and time.

BamPI checks the file first. A file made for another printer model or another nozzle size is not sent to the printer. The filament type and colour in the file are matched with the AMS slots.

![Setting a start time](screenshots/en/start-time.png)

## Queue

The queue gives each job to the first free printer that fits: right model, right nozzle, filament loaded and the bed cleared. You can move jobs up and down, cancel them, or change the start time. If a job is waiting, the queue says why.

If a print is set for a certain time and the printer is not ready, the server waits 10 more minutes. After that the job is marked as not started, with the reason.

To take a printer out of the queue, press **Take out of queue** on its card. The queue then sends it nothing new, but a print that is already running continues. Prints for any free printer go to the others, and prints meant only for this printer wait. You can still start a print on it by hand. **Return to queue** puts it back.

<img src="screenshots/en/out-of-queue.png" alt="Printer taken out of the queue" width="360">

![Queue page](screenshots/en/queue.png)

## Orders and cost

An order groups prints that belong together, for example 60 phone stands. BamPI counts the finished parts, print time, filament, electricity and cost, for the whole order and per part. Failed prints are included in the cost.

You enter the currency, the electricity price and the price per kilogram for each filament type.

![Orders page](screenshots/en/orders.png)

## Statistics

Finished and interrupted prints, print time, filament, electricity and cost, in total and for each printer. You can choose 7 days, 30 days, a year or all time.

![Statistics page](screenshots/en/stats.png)

## Print history

A list of all prints with the file, printer, start, end, result, filament, the person who started it, electricity and cost. You can search by file name and filter by printer, user and period.

Prints started from Bambu Studio are listed too, but without the filament weight.

![Print history page](screenshots/en/history.png)

## Power

This page helps when many printers share a weak power line. It shows the estimated power and current now, the possible maximum and the load on each of three phases.

You choose the phase of each printer and one of two rules for each phase:

- **Auto**: enter the amps of the circuit breaker. The queue starts the next printer only when its heating fits. 20 % is kept in reserve.
- **Manual**: set a pause in minutes between starts.

Printers do not report watts, so the numbers are estimates based on the printer's state and Bambu Lab's published table. BamPI does not see other devices on the line, and it does not replace electrical protection.

![Power page](screenshots/en/power.png)

## Maintenance

BamPI counts the printing hours of each printer and shows when to clean, lubricate or check something. Press **Done** after the work, and the count starts again. An administrator can change the intervals and enter the hours printed before BamPI was installed.

![Maintenance page](screenshots/en/maintenance.png)

<img src="screenshots/en/maintenance-intervals.png" alt="Maintenance intervals" width="420">

## Storage

Here you see the USB drives in the Raspberry Pi and the free space. You choose which drive keeps print files and which keeps the database, and you can remove a drive safely.

If the drive with the database is removed, you can still control the printers.

![Storage page](screenshots/en/storage.png)

## Adding a printer

BamPI looks for printers in the network and lists the ones it finds. You then enter only the Access Code. You can also enter everything by hand: name, model, IP address, serial number and Access Code. These are on the printer's screen.

If a printer gets a new IP address, the server finds it again by its serial number.

![Add printer page](screenshots/en/add-printer.png)

## Settings

- **Language**: English, Ukrainian, German, French, Spanish, Italian, Polish and Russian.
- **Users**: an administrator can do everything. An operator works with files, the queue, orders and prints, but cannot change printers, users, prices or storage.
- **Cameras**: choose how many can be live at once.
- **Backup**: save printers, users, queue, history, orders and settings to one file and restore them from it. Print files are not included. The backup contains the printers' Access Codes, so keep it safe.
- **Network**: see how the Raspberry Pi is connected and add another Wi-Fi network. A network cable works without any settings.
- **Remote access**: connect from outside your home through Tailscale. You need your own Tailscale account.
- **Server update**: the Windows program can update the server on the Raspberry Pi. If the new version does not start, the Pi goes back to the previous one.

![Settings page](screenshots/en/settings.png)

![Backup, cameras and network](screenshots/en/settings-backup-network.png)

## Android app

The app has the same pages as the Windows program, except for updating the server. You can also share a file to BamPI from another app. When the server has a newer version of the app, the app offers to install it.

![Android app](screenshots/en/android.png)

## Installation

1. Download `BamPI-Setup.exe` from the [Releases](../../releases) page and open it. The program is not signed, so Windows may show a warning. Choose **More info**, then **Run anyway**.
2. Choose a language. If you want to look first, open the demo. It works without a Raspberry Pi and without printers.
3. Prepare the SD card. The installer downloads Raspberry Pi OS from the official site and writes it to the card with your settings. **Everything on the chosen card is erased.**
4. Put the card into the Raspberry Pi and turn it on. The first start needs the internet and takes several minutes.
5. Install BamPI on the computer from the same installer and sign in with the name and password you chose. You can choose the folder and whether to have a shortcut on the desktop.
6. Add your printers.
7. For Android, open the address of the Raspberry Pi in the phone's browser and download the app, or take `BamPI.apk` from the Releases page.

![Installer, first page](screenshots/en/installer.png)

![Installer, settings for the Raspberry Pi](screenshots/en/installer-settings.png)

![Installer, BamPI on the computer](screenshots/en/installer-app.png)

## What has been tested

BamPI is a new program, so please read this before you rely on it.

- Printing from the server, filament colour matching and the finished state were checked on a real X2D with a Raspberry Pi 3.
- Other printer models are supported according to the documented and community-known protocol, but were not checked on real printers.
- Raspberry Pi 4 and 5 were not checked yet.

If something does not work with your printer, please write on the [Issues](../../issues) page.

## Responsibility

The author has tested BamPI on their own printer. You use BamPI at your own risk: the author is not responsible for any damage to your printers.

## Limits

- Only `.gcode.3mf` files are accepted. BamPI does not slice models.
- Printers without LAN Only and Developer Mode cannot be controlled.
- A Raspberry Pi 3 Model B works only with 2.4 GHz Wi-Fi.
- A Wi-Fi network that allows only WPA3 is not supported. Use WPA2 or WPA2/WPA3.
- The connection between the program and the server is not encrypted. Do not open the server to the internet. Use Tailscale for access from outside.

## Privacy

BamPI has no advertising and collects no statistics about you. Printer data, Access Codes and history stay on your Raspberry Pi. The internet is used to download the system and its parts during installation, to check the time, and for Tailscale if you turn it on.

## Support

BamPI is free. If it is useful to you, you can support the author on [Ko-fi](https://ko-fi.com/bampi). The **Support** item in the menu opens the same page. No function depends on it.

## Licence

BamPI is free to download and use. The source code is not published. Copying, changing or selling BamPI is not allowed without the author's permission.

BamPI uses libraries of other projects, which keep their own licences. See [the list and the licence texts](licenses/third-party-licenses.txt).

Bambu Lab, Bambu Studio and the printer names are trademarks of their owners. They are used here only to say which printers BamPI works with.
