# Genealogy Tools

**English** · [한국어](README_ko.md)

Free tools for genealogists working with East Asian records.

**About this repository:** it is a download site only. It holds the ready-to-install apps and the pages for
downloading them - no source code. The source is kept privately, and new versions are added here only by the
maintainer. Problems and suggestions are welcome as [issues](https://github.com/chulkeesung/gentools-bin/issues).

## 족보읽기 Reading Jokbo

Tools for reading Korean genealogies (족보), in one app:

- **CJK-Year-Calculator** - Korean, Chinese and Japanese reign years and sixty-year-cycle names to Western years
- **Hanja→Hangul** - Hanja (漢字) names and text to Hangul (한글), optionally on to Roman letters
- **Hangul→Roman** - Hangul to Roman letters (Revised Romanization, customary surname spellings)
- **Korean-Chess** (장기) - for a break

It has no ads and needs no account. It collects no data, except that Name-Search sends your searches to FamilySearch.

| | Android phone (`.apk`) | iPhone (web page) | Computer (`.jar`) |
|---|---|---|---|
| Runs on | Android 7.0 or later | Safari on an iPhone or iPad | Mac, Windows or Linux with Java 26 or later |
| Works offline | yes, everything | yes, after the first visit | yes, except Name-Search |
| Also has | | | **Name-Search** in FamilySearch's Korean genealogy collection (needs the internet and a FamilySearch sign-in) |
| How it looks | an app with its own icon | an icon on the home screen that opens the app full screen | a page in your web browser, served by the program on your computer |

## Download

Tap or click a download link - the download starts right away.

<!-- downloads:start -->
| | Windows | Android | iPhone | Computer (Java) |
|---|---|---|---|---|
| **[족보읽기 Reading Jokbo](#족보읽기-reading-jokbo)** <br><sub>v1.1.0</sub> | Coming soon | [Download .apk](https://github.com/chulkeesung/gentools-bin/raw/main/bin/reading-jokbo-1.1.0-android.apk) | [Open in Safari](https://chulkeesung.github.io/gentools-run/) | [Download .jar](https://github.com/chulkeesung/gentools-bin/raw/main/bin/reading-jokbo-1.1.0-desktop.jar) |

Previous versions: [족보읽기 Reading Jokbo 1.0.52 .apk](https://github.com/chulkeesung/gentools-bin/raw/main/bin/reading-jokbo-1.0.52-android.apk) · [족보읽기 Reading Jokbo 1.0.52 .jar](https://github.com/chulkeesung/gentools-bin/raw/main/bin/reading-jokbo-1.0.52-desktop.jar)
<!-- downloads:end -->

The [`bin`](bin/) folder keeps the current version and the one before it. On Windows, use the `.jar` until a Windows
installer (`.exe`) is ready.

- **Android phone:** see [Android phone: install and use the `.apk`](#android-phone-install-and-use-the-apk)
- **iPhone:** see [iPhone: use it in Safari](#iphone-use-it-in-safari)
- **Computer:** see [Computer: install and run the `.jar`](#computer-install-and-run-the-jar)

### Verifying downloads (optional)

The `bin` folder has a [`SHA256SUMS.txt`](bin/SHA256SUMS.txt) file. To check a download, run
`shasum -a 256 <downloaded-file>` (Mac, Linux) or `Get-FileHash <downloaded-file>` (Windows PowerShell, prints the
same digits in capitals) and compare the result with the matching line.

---

## Android phone: install and use the `.apk`

### Install (about 2 minutes)

1. **On the phone**, open **github.com/chulkeesung/gentools-bin** in Chrome (or the link you were sent).
2. In the **Download** table, tap **Download .apk**. The download starts right away. If Chrome asks whether to
   download the file or warns that it might be harmful, tap **Download** / **Download anyway**.
   - If you landed on the file's own GitHub page instead (it says the file is too big to show), tap **View raw**.
3. When the download finishes, tap **Open** (or open the **Files** app ▸ **Downloads** and tap the file).
4. **The first time only**, Android says it isn't allowed to install unknown apps from this source:
   tap **Settings**, turn on **Allow from this source**, then tap back (◁).
   - Samsung: **Settings ▸ Apps ▸ ⋮ ▸ Special access ▸ Install unknown apps ▸ Chrome** (or **My Files**) ▸ **Allow**.
5. Tap **Install**. If **Google Play Protect** says it doesn't know the app (it isn't from Google Play), tap
   **More details ▸ Install anyway**. If it offers to scan the app, either answer is fine.
6. Tap **Open**. From now on, open it from its icon, **족보읽기 Reading Jokbo**, on the home screen or in the app list.

You can turn **Allow from this source** off again afterwards; it is only needed while installing.

### Use

The menu bar at the bottom has **Hanja→Hangul**, **Hangul→Roman**, **CJK-Year-Calculator** (opens first),
**Korean-Chess** and **About**, then the language (**EN ▾**): choose English or 한국어 for every screen; the app
remembers it. **About** shows the app's version.

- **CJK-Year-Calculator:** pick a **Region** (Korea, China or Japan), then choose the dynasty, king or era, and reign
  year from lists, or type them. The sixty-year-cycle name fills in by itself; you can pick your own, and a warning
  shows when it doesn't match the reign year. For the Korean Empire's eras (건양, 광무, 융희) the list names their
  king, and Convert adds the year in his count (광무 3년 = 고종 36년).
- **Hanja→Hangul** and **Hangul→Roman:** type one name per line and choose **Names** (surnames read and spelled
  correctly: 金 → 김 → Kim) or **Running text**. Characters with more than one reading are listed for review;
  **Auto-resolve ambiguous** picks one instead. For a Hanja you can't read, tap **✍ Write a Hanja by hand**, write it
  in the box, and tap the right one among the suggestions (each shown with its reading) to add it to the text. If
  it isn't there, tap **More ›** at the end of the suggestions for the next ones;
  **‹ Back**, next to it, goes back a page.
- **Korean-Chess:** play against the computer or another person; the game keeps going while you use other menus.
  **Background** changes the screen's color (for example a darker or warmer one that is easier on the eyes), or
  pick your own with **Custom…**.

Everything works without the internet; the chosen region and the game history stay on the phone.

### Update to a newer version

Download the newer `.apk` (steps 1-3) and tap **Install** (or **Update**). The app is replaced; your settings and
game history stay. An older version can't be installed over a newer one.

### Uninstall

Touch and hold the app's icon ▸ **App info** (or ⓘ) ▸ **Uninstall**.

### If something goes wrong

| What you see | What to do |
|---|---|
| "App not installed" or "package conflicts with an existing package" | A copy from somewhere else (a test version) is installed. Uninstall it, then install again. |
| "There was a problem parsing the package" | The download was cut off, or Android is older than 7.0. Download the file again. |
| The file isn't in Downloads | Open Chrome ▸ ⋮ ▸ **Downloads**, or the **Files** app ▸ **Downloads**. |
| Play Protect blocks it | **More details ▸ Install anyway**. |

---

## iPhone: use it in Safari

On an iPhone the app is a web page that works like an app: nothing to download, no App Store.

### Add it to the home screen (once)

1. **On the iPhone**, open **https://chulkeesung.github.io/gentools-run/** in **Safari** (or tap **Open in Safari** in the **Download** table).
2. Tap the Share button (a square with an arrow) ▸ **Add to Home Screen** ▸ **Add**. If you don't see
   **Add to Home Screen**, scroll down the list.
3. From now on, open it from its icon, **족보읽기**, on the home screen.

After the first visit it works without the internet.

### Use

As on the Android phone: see [Use](#use). The language, the chosen region and the game history stay on the iPhone.

### Update to a newer version

It updates by itself: when the iPhone is online, opening the app fetches the newer version, and the next time you open
it, it shows. The version is under **About**.

### Remove

Touch and hold its icon on the home screen and remove it. Its settings and game history are removed with it.

---

## Computer: install and run the `.jar`

The `.jar` is a Java program. It runs a small server on your computer, and you use it in your web browser.

### 1. Install Java (once)

It needs **Java 26 or later**. A free one is Temurin, at [adoptium.net](https://adoptium.net/temurin/releases/).
Choose the newest version (27 or higher), not the 25 LTS it may show first:

- **Windows:** choose Windows, x64, **JDK**, the **.msi** file; run it and click through (**Add to PATH** is already on).
- **Mac:** choose macOS, **aarch64** for Apple chips (M1 and later) or **x64** for Intel, **JDK**, the **.pkg**
  file; open it and click through. (With Homebrew: `brew install --cask temurin`.)
- **Linux:** Temurin's `.tar.gz`, or your distribution's package if it offers version 26 or higher.

Then check it in a **new** terminal window - Windows: Start ▸ **PowerShell**; Mac: ⌘-Space, type **Terminal**,
Return:

```
java -version
```

It must print version **26** or higher.

### 2. Download the `.jar` (once per version)

Click **Download .jar** in the **Download** table above. The download starts right away and lands in your
**Downloads** folder. If the browser asks whether to keep the file, choose **Keep**. (On the file's own GitHub
page, click **Raw**.) To check the download, see [Verifying downloads](#verifying-downloads-optional).

### 3. Start it (each time you use it)

In a terminal window, go to the folder and start it **with the word `web`** (use your file's version):

| Mac (Terminal) | Windows (PowerShell) |
|---|---|
| `cd ~/Downloads` | `cd $HOME\Downloads` |
| `java -jar reading-jokbo-1.1.0-desktop.jar web` | `java -jar reading-jokbo-1.1.0-desktop.jar web` |

Tip: type `java -jar reading` and press **Tab** to complete the file name. Don't double-click the `.jar`: nothing
visible happens.

The program calls itself `GenealogyTool`. It is running when it prints:

```
GenealogyTool web app running (v<version>). Open:
  on this Mac:  http://localhost:8080/
  ...
Press Ctrl+C to stop.
```

If the computer asks whether Java may accept incoming connections (Mac) or shows a Windows Defender Firewall
window, you can choose **Deny**: it is only needed for phones on your Wi-Fi. Choose **Allow** (on Windows: Private
networks only) just on a network you trust. On public Wi-Fi (a library or café), start it with `--host 127.0.0.1`
(see step 5), especially before signing in to FamilySearch for Name-Search.

### 4. Open it

In your web browser, go to **http://localhost:8080/**. The menu bar at the bottom has **Hanja→Hangul**,
**Hangul→Roman**, **Name-Search**, **CJK-Year-Calculator** and **Korean-Chess**, then the language (**EN ▾**). The
menus work as on the phone (see [Use](#use)); Name-Search is only here (see [Name-Search](#name-search-computer-only)).
The version shows at the bottom of the page.

A phone or tablet on the same Wi-Fi can use it too: open the other `http://…:8080/` address it printed.

### 5. Stop it

Press **Ctrl+C** in the terminal window (closing the window also stops it). Next time, repeat steps 3 and 4.

Options go after `web`: `--port 8081` uses another port (then open http://localhost:8081/); `--host 127.0.0.1`
keeps it to this computer only.

### Name-Search (computer only)

Finds your family in FamilySearch's **Korea, Collection of Genealogies, 1200-2014**. Do this on the computer, not on a
phone.

1. **Connect your FamilySearch sign-in** (once per browser tab): on the Name-Search screen, drag the
   **족보 도우미 ⇠ FamilySearch** button to your browser's bookmarks bar, sign in at familysearch.org, and click that
   bookmark there. The app reopens showing **✓ Connected**. Or paste your `fssessionid` under **Why a bookmark? /
   paste the session id instead**. **Search FamilySearch** stays off until FamilySearch accepts the session and the
   page shows **✓ Connected**. The session stays in that browser tab and goes only to FamilySearch.
2. **Enter names:** your name, gender and language (required), and if you like your parents and paternal
   grandparents, in Hangul or Hanja. The language tag picks the FamilySearch site and the script names are searched
   in: `ko` as typed, `ko-Hang` Hangul, `ko-Latn` romanized.
3. **Matching:** each name is matched exactly; tick **Loose** beside a name to allow close spellings of that name
   only. **Jokbo only** (on by default) searches just the Jokbo collection; untick it to search every FamilySearch
   Genealogies collection.
4. **Search FamilySearch** runs each search exactly as shown, with its query beside it. Results show names, clan
   (본관), a link to the scanned Jokbo pages, dates and relatives. If a search finds nothing, the page suggests ways
   to loosen it (a name Loose, a name left out, all collections) and runs one only when you click it.

### If something goes wrong

| What you see | What to do |
|---|---|
| `java` is not recognized / command not found | Java isn't installed, or the terminal was opened before installing: open a new one. Windows: run the `.msi` again with **Add to PATH**. |
| `UnsupportedClassVersionError ... class file version 70.0` | Java is older than 26: install the newest Java (step 1). |
| `Unable to access jarfile` | Wrong folder or name: `cd` to Downloads first; use Tab to complete the name. |
| `Address already in use` | It is already running in another window (use that one, or stop it), or add `--port 8081`. |
| The page doesn't open | Is the terminal still showing "running"? Type the address exactly: `http://localhost:8080/` (http, not https). |
| Name-Search shows **Not connected** | Your FamilySearch session is expired or you aren't signed in: sign in at familysearch.org again, then click the bookmark or paste a fresh `fssessionid`. |

---

## Reporting problems

Open an [issue](https://github.com/chulkeesung/gentools-bin/issues) and include the app's version, your device and
its system version, and what you entered, expected and got.

## License

[MIT](LICENSE) © Chulkee Sung
