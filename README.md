# HP Smart Alternative (HSA)

[![Latest release](https://img.shields.io/github/v/release/othniel-Anthony/HP-Smart-Alternative-HSA?label=download)](https://github.com/othniel-Anthony/HP-Smart-Alternative-HSA/releases/latest)
[![Website](https://img.shields.io/badge/website-HSA-cd2e2d)](https://othniel-anthony.github.io/HP-Smart-Alternative-HSA/)

HSA is a Windows app for the everyday things you do with a printer: print, scan, copy, check the ink, and open the printer's own settings page. It does what HP Smart does for those jobs, but it doesn't need an HP account, and it isn't limited to HP printers. It talks to the printer directly, so most printers made in the last decade or so work, and so does anything that has a normal Windows driver.

It's a single `.exe`. Run it as it is, or let it install itself (Start menu entry, *Apps & features*, automatic updates).

![The home screen](docs/screenshots/home-dark.png)

> The screenshots in this README were taken against a simulated printer, which is why it's called "Fake HP OfficeJet Pro 9999".

## Download

Grab `HSA-<version>-win-x64.exe` from the [latest release](https://github.com/othniel-Anthony/HP-Smart-Alternative-HSA/releases/latest) and double-click it. That's it.

- **Windows 10 (1809 or newer) or Windows 11.** You don't need .NET or anything else installed; it's all inside the file.
- **The first start takes a few seconds** while the app unpacks itself. After that it opens quickly.
- **Windows will probably stop you the first time.** You will see a *Windows protected your PC* box (or an "are you sure you want to run this?" prompt) saying the publisher is unknown. The exe isn't code-signed yet, because that takes a paid certificate. Click *More info*, then *Run anyway*. To stop it asking, right-click the exe, choose *Properties* and tick **Unblock**, or install with the script described below. Each release lists a SHA-256 checksum so you can check the download.
- **Windows Firewall may ask about network access** the first time. Allow it on private networks; that's how the app finds printers on your Wi-Fi.
- **Internet needed at least once a week.** HSA checks GitHub for a new version when it starts. It has to get through once before it first opens; after 3 days without getting through it warns you, and after 7 days it stays closed until it can.
- **Installing and updating.** The first time you start a copy that isn't installed, HSA offers to install itself (also in *Settings > Updates and installation*): it copies itself to `%LOCALAPPDATA%\Programs\HP Smart Alternative`, adds a Start menu shortcut and an *Apps & features* entry, and needs no administrator rights. A few seconds after it starts, HSA looks for a newer release on GitHub (at most twice a day; you can switch this off) and offers to download it and restart into it. The download is checked against the SHA-256 published with the release and refused if it doesn't match. Updating works from version 0.16.0 on.
- If you'd rather have a Start menu shortcut and an entry in *Apps & features* without running HSA first, the `.zip` in the release has a small per-user installer script (`Install-HSA.ps1`). It doesn't need admin rights, and it clears Windows' "downloaded from the internet" mark on the installed copy so the app opens without that box.

## What you can do

### Print PDFs and photos
Drop in PDFs and photos (JPG, PNG, BMP, GIF, TIFF) and set copies, colour or black and white, two-sided, paper size, how the page is fitted, quality, and which pages. You get a preview first. If the printer has a Windows driver, HSA prints through it. If it doesn't, HSA sends the job straight to the printer over IPP, which also works for printers connected by USB.

### Scan to searchable PDF with OCR
Scan from the glass or the document feeder, one side or both. There are presets (Document, Black & white, Photo, ID card, Book, Feeder) and you can change anything they set. Scanned pages show up in a strip you can reorder. For each page you can rotate, crop, auto-crop to the document, straighten a crooked page, switch to grayscale or black and white, adjust brightness and contrast, type text onto it, or sign it. Save as PDF, JPEG, PNG or TIFF. If you tick the box, the PDF is searchable. A page that went in sideways is turned upright for the saved PDF. There's also a **Copy text** button that reads the page with Windows' built-in text recognition, and a **Camera** button if you'd rather photograph a document.

### Copy and ID card mode
Scan and print in one go, with copies, colour, quality, paper and scaling. There's an ID card mode that scans both sides and puts them on one page.

### Free Epson waste-ink counter reset & Ink charge
When an Epson printer is selected, an extra *Epson maintenance* page appears. Over the USB cable you can print a nozzle check, clean the print head, reset the printer (clears the Windows queue and sends it a reset) and reset the **waste-ink counters** (the "Service required" state). The counter reset reads the counters, saves a backup of the printer's memory, writes the model's reset values, checks each one, and puts everything back if the printer refuses a write; an *Undo last reset* button restores the backup. The model database is built into the app (see below), and the reset only clears the counter: clean or replace the waste ink pads first, or ink can leak. Cleaning comes in three levels, plus an **Ink charge** button (Epson's power cleaning) that primes the print head and tubes, for a new or long-unused printer or stubborn clogs; it uses a lot of ink and fills the waste pads faster.

### HP printhead cleaning, alignment & ink levels
When an HP printer is selected, an extra *HP maintenance* page appears: ink levels (over USB or the network), printhead cleaning in levels, printhead alignment, and print quality and check reports. What it offers comes from the printer itself, so it only shows what your model supports. Printers that align by picking numbered patterns are pointed to the printer web page.

### Canon maintenance
When a Canon printer is selected, an extra *Canon maintenance* page appears (over USB): cleaning and deep cleaning (all colours, black only, colours only), automatic head alignment, and the nozzle check and alignment check pages. Canon printers do not report their state over this channel, so HSA waits about as long as each job normally takes. This page has not yet been tried on a real Canon printer. Resetting Canon's ink absorber counter is not supported (it needs a model-specific service mode).

### Brother ink levels, waste counters & head cleaning
When a Brother printer is selected, an extra *Brother maintenance* page appears (over USB): ink levels, head cleaning (all colours, black only or colours only, at Normal, Strong or Strongest), the print quality check sheet, and the printer's own waste counters and details. The ink levels and counters were read from a real MFC-J5955DW; the cleaning and check-sheet commands are the ones Brother's own Windows driver sends. Head alignment and resetting the ink absorber are not supported: Brother only offers them on the printer's own screen or service menu, and its own Windows software has no command for them.

### Shortcuts, printer status & USB web page
**Shortcuts.** Save a scan or copy with all its settings as a one-click card: "Scan receipt", "Copy ID card", whatever you do often. You can have it save to a particular folder, open the result, or print it as well.

**Check on the printer.** See ink or toner levels, the printer's status and any warnings, and the jobs waiting on it (you can cancel them). **Print test page** on the home screen prints a colour test page, and there's a separate diagnostic page with colour patches, gradients and a nozzle grid for chasing print-quality problems. **Find this printer** makes it flash or beep. **Copy support report** puts the details you'd want in a bug report on the clipboard.

**The printer's own web page.** Almost every network printer has a settings page served by the printer itself. HSA shows it inside the app. Many HP printers also serve it over their USB cable, and HSA can open that too (see below).

![Scanning](docs/screenshots/scan-light.png)

## What isn't here

HP Smart has a few features that depend on HP's online services, and those can't be reproduced by an independent app: HP+ and Instant Ink sign-up, printing from anywhere over the internet, Mobile Fax, and saving scans to HP's cloud.

## Honest status

It hasn't been tried on a wide range of real printers yet, so here is what has and hasn't been checked.

**Checked with automated tests during development** (unit tests plus tests that drove the real app):
- Finding printers on the network, adding one by IP address, reading ink levels and status.
- Printing through a real Windows driver (the "Microsoft Print to PDF" printer), and printing straight to a printer over IPP, including every option.
- Scanning from the glass, the feeder and both sides, against a simulated scanner, with the "busy, try again" behaviour real scanners show.
- Editing, text recognition, searchable PDFs, copy, shortcuts, settings, the installer.

**Not yet tried on the real thing:**
- Opening a printer's web page over a USB cable with a real HP printer. The code that does it was checked against a simulated device, but it hasn't been proven on a real printer yet.
- Scanning through the Windows scanner driver (the fallback for older scanners).
- Putting ink on paper with a physical printer.
- Taking a photo with the camera button, and drawing a signature (the signature box opens, but it was only tested without drawing).

If something doesn't work with your printer, please [open an issue](https://github.com/othniel-Anthony/HP-Smart-Alternative-HSA/issues) and paste in the support report (*Printer & supplies → Copy support report*). It's the quickest way to see what your printer is doing.

## Epson counter reset: the model database

The counter reset needs, for each model, the memory addresses and access keys. The release builds have that database built in (about 1,450 models), taken from the Apache-2.0 [EWR](https://github.com/RxNaison/Epson-Waste-Reset) project, which in turn builds on reinkpy, ez-reset, reink and Gutenprint; see `THIRD-PARTY-NOTICES.md` and the `licenses` folder in the download. There is nothing to choose. A file named `epson-database.json` in `%LOCALAPPDATA%\HP Smart Alternative` or next to `HSA.exe` overrides the built-in one (or use *Use a different database file…* on the *Epson maintenance* page). HSA finds the model from what the printer reports about itself, and refuses to act if the printer and Windows disagree about the model or the model isn't in the database.

## Printer web page over USB

Lots of HP printers expose their settings page, and the same print/scan services a network printer has, through a special interface on the USB cable. HSA finds those interfaces, talks to the one that Windows has attached to the generic `WinUSB` driver, and opens a private local address (something like `http://127.0.0.1:52810/`) that only your PC can see. The web page, the ink levels and scanning then work the same as they would over Wi-Fi.

A few things to know:
- Settings → *Advanced settings* → *USB printer connections* shows what Windows reports for each interface and whether HSA can open it.
- HSA doesn't install or replace any drivers. Printing and WIA scanning keep using the normal ones.
- Only one program can use that interface at a time, so close any other printer app that is using it first.
- Not every printer has one. Entry-level HP inkjets (the DeskJet 1000 / 2000 class) answer over USB with ink levels but have no web page. Many Epson printers have no USB web interface at all, so over a plain USB cable HSA can print and scan through the Windows drivers but can't show a web page or ink levels; connect the printer to your network (Wi-Fi or Ethernet) for those.

## Troubleshooting

**My printer isn't listed.** Give it a moment and press the refresh button at the top. If it's on your network but still missing, use **Add by IP** and enter its address (you can add a port, like `192.168.1.50:8080`). Your router's device list or the printer's network page will show the address.

**It finds the printer but can't scan.** Some older printers don't offer network scanning. If Windows can scan with it, HSA will use that route, so make sure the printer's scanner driver is installed.

**"Copy text" says no language is installed.** Windows needs an OCR language pack. Open Settings → Time & language → Language & region, and make sure your language has *Optical character recognition* installed.

**Where does it keep things?** Settings are in `%LOCALAPPDATA%\HP Smart Alternative` and scans go to `Documents\HSA Scans` unless you pick another folder in Settings.

## Licence and disclaimers

HSA is free to use. It is not open source: all rights are reserved, and you may not redistribute or reverse engineer it. See [LICENSE](LICENSE). Versions up to 0.18.20 were released under the MIT Licence. Parts made by others keep their own licences, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

This is an independent project. It isn't made by, affiliated with or endorsed by HP Inc. "HP", the HP logo and "HP Smart" are trademarks of HP Inc. The app icon is based on the HP logo and is here for personal use; it is not covered by the licence above.

Made by Othniel Anthony / [Circuit & Ink](https://circuitink.tech).
