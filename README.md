# RadioDJ Track History List Maker v1.23

A Windows companion utility for **RadioDJ v2.0.4.8 or newer**. It monitors RadioDJ's Now Playing file, identifies newly played tracks, and maintains both a recent-play list and a persistent track history.

> **Current release:** v1.23  
> **Platform:** Windows 10/11 (64-bit)  
> **Author:** JackRabbit Radio Software

<img width="1223" height="776" alt="THLM-Main" src="https://github.com/user-attachments/assets/f184e4ee-56b7-4739-9c1d-40fb10077117" />

## Overview

RadioDJ Track History List Maker is a companion utility for RadioDJ. It watches the Now Playing text file produced by RadioDJ and records track changes. Track information is expanded with details from the RadioDJ database when available.

The program can maintain a plain-text history file that can be placed in a synchronized cloud folder or a network share. This makes it possible to check recently played tracks from another device.

The application also includes optional file outputs for Grafana integrations. The Grafana-related files are supported by this release; a separate Grafana panel and its supporting program are still under development and have **not** been publicly released.

This started as a small script to create a song-history text file that I could view on my phone or tablet. I wanted to learn how to build larger GUI applications, so it gradually grew into this project. If you find it useful or have suggestions, feel free to leave feedback.

## Features

- Monitors RadioDJ's Now Playing file for track changes.
- Displays the current track and the **10 most recently played tracks**, newest first.
- Retrieves track details from the RadioDJ database, including play time, duration, artist, title, genre, SubCategory, track type, and play count.
- Maintains a persistent **Track History** containing all logged tracks.
- Saves the track history in a UTF-8, tab-separated data file that survives application restarts.
- Optionally writes a simple, newest-first plain-text history file suitable for cloud-synchronized folders or network shares.
- Supports configurable exclusion rules to ignore bumpers, sweepers, station IDs, and other unwanted items.
- Provides optional Grafana output files: a Last 10 list and an ON AIR Prometheus-format file copy.
- Offers four selectable color themes.
- Uses custom-drawn track grids with selectable row heights and text wrapping.
- Allows independent row-height settings for the Main and Track History tabs.
- Can minimize to the Windows system tray or hide there when the window's Close button is used.
- Supports AutoStart, so monitoring can begin automatically when the program launches.
- Includes an editable INI configuration tab.
- Remembers window size and user interface settings.
- Prevents multiple instances from running at the same time.
- Supports optional diagnostic logging with the `-DEBUG` command-line argument.

## Requirements

- Windows 10 or Windows 11, 64-bit.
- RadioDJ v2.0.4.8 or newer.
- MariaDB v12.0 or newer (these are the versions used for development/testing; older versions may work but have not been confirmed).
- The MySQL command-line client, `mysql.exe`, available for the program to locate.
- Access to RadioDJ's Now Playing text file.
- Write access to the folders where the history and optional Grafana output files will be stored.

The application uses `mysql.exe` to query the RadioDJ database. It does not require a separate database connector or ODBC configuration.

## Installation

1. Download and extract the program files from the GitHub release.
2. Place the executable and its INI file in a convenient folder.
3. Open the INI file and configure the file paths and database connection settings described below.
4. Configure RadioDJ to write the Now Playing file in the expected format (see [RadioDJ configuration](#radiodj-configuration)).
5. Start the program and verify that the current track and track details are being detected.

Keep the executable and its INI file together unless you have deliberately configured a different INI location.


## RadioDJ configuration

The program reads the Now Playing text file created by RadioDJ. The track text should contain the artist and title, with optional SubCategory and Genre IDs at the end.

### 1. Configure Stream Titles

1. Open RadioDJ.
2. Go to **Options > Stream Titles**.
3. In **File Type Titles**, select **Music**.
4. Set the format to one of the following:

   **Artist, title, SubCategory ID and Genre ID:**

   ```text
   $artist$ - $title$  $subcat-id$  $genre-id$
   ```

   **Artist, title and SubCategory ID only:**

   ```text
   $artist$ - $title$  $subcat-id$
   ```

   **Artist and title only:**

   ```text
   $artist$ - $title$
   ```

The numeric IDs must be separated from the artist/title text by spaces. The program uses these IDs to look up readable SubCategory and Genre names in the database.

You can also configure formats for other RadioDJ file types if desired.

### 2. Configure the Now Playing file

1. In RadioDJ, go to **Options > Plugins > MetaData Export > File**.
2. Set **Target File** to the full path where RadioDJ should write the Now Playing text file.
3. Use that same path for `NowPlayingTrackFile` in the program's INI file.

Example:

```text
R:\RadioDJ_temp\JRR_Now_Playing.txt
```
<img width="637" height="513" alt="THLM-Stream Titles" src="https://github.com/user-attachments/assets/86a5a1e7-d054-4a68-8e84-5a7e81c8573b" />
<img width="786" height="480" alt="THLM-Metadata export" src="https://github.com/user-attachments/assets/d34afc7c-d46c-4bb8-82d6-8950399fb91a" />

## Configuration (INI file)

The INI file can be edited in an external text editor or directly from the program's **Settings/INI** tab.

The main settings are grouped as follows.

### `[Database]`

| Setting | Description |
|---|---|
| `Server` | MariaDB server address. Defaults to `127.0.0.1`. |
| `Database` | RadioDJ database name. The program's default is `radiodj20341`. |
| `Username` | Database username. The program's default is `root`. |
| `Password` | Database password. |

### `[Main]`

| Setting | Description |
|---|---|
| `NowPlayingTrackFile` | Full path to the Now Playing text file generated by RadioDJ. Required. |
| `RadioDJTrackHistoryList` | Optional plain-text history output file. A new entry is placed at the top. |
| `RadioDJTrackHistoryListForGrafana` | Optional output file containing the numbered Last 10 Played Tracks list for a Grafana integration. |
| `TrackHistoryDataFile` | Persistent tab-separated data file used to restore the Track History and Last 10 lists after a restart. If blank, a file named `RadioDJ_Track_History_List_Maker_TrackHistory.tsv` is created beside the INI file. |
| `TrackHistoryMaxRows` | Maximum number of rows displayed in the Track History tab. Default: `10000`. The accepted range is 100 to 200000. The data file itself retains the logged history. |
| `AutoStart` | Set to `1` to begin monitoring automatically at launch; set to `0` to start manually. |
| `ExclusionList$(1)`, `ExclusionList$(2)`, etc. | Numbered exclusion strings. A track is skipped when its expanded name contains one of these strings. |

### `[TrackTypes]`

Optional overrides for RadioDJ track-type names. Use keys such as `Type0`, `Type1`, and so on, up to `Type30`.

The built-in names include Music, Jingle, Sweeper, VoiceTrack, Commercial, Internet Stream, Other, Variable Duration File, Podcast, Request, News, Playlist Event, File By Date, Newest From Folder, and Teaser. Add an override only when you want a different label.

### `[Window]`

These settings are maintained by the program:

| Setting | Description |
|---|---|
| `Width`, `Height` | Last normal window dimensions. |
| `Theme` | Selected color theme. |
| `RowsMain` | Number of display rows per track in the Main tab (1–3). |
| `RowsHistory` | Number of display rows per track in the Track History tab (1–3). |
| `CloseToTray` | Whether clicking the window's Close button hides the program in the tray instead of exiting. |
| `MinimizeToTray` | Whether minimizing the window hides it in the tray. |

Older INI files may contain `RowsPerTrack`, the previous shared row-height setting. The program uses that value as the initial setting for both lists when the newer individual settings are absent, then removes the old key when it saves its managed settings.

### Exclusion rules

Exclusions are matched against the expanded track name, without regard to letter case. The expanded name can include the artist, title, SubCategory, and Genre. This means you can exclude items using a SubCategory name as well as a filename or title fragment.

For example, an exclusion string of `WEATHER` will skip a track whose expanded name contains `WEATHER`.

The Main tab displays the loaded exclusions and the number of active entries.

<img width="1223" height="776" alt="THLM-config" src="https://github.com/user-attachments/assets/5136015f-4ab5-4649-b3c4-13718c939ba0" />
<img width="1223" height="776" alt="THLM-Main" src="https://github.com/user-attachments/assets/e73ff44f-c77c-45ca-b8ae-6506350dd66f" />

## Using the program

The application has four tabs.

### Main

The Main tab is the live monitoring screen. It displays:

- **Current Track:** the currently detected track.
- **Last 10 Played Tracks:** the ten most recent logged tracks, with the newest at the top.
- **Status:** whether monitoring is running, stopped, or processing a track.
- **Elapsed time:** time since the last detected track change.
- **Start Monitoring / Stop Monitoring:** starts or stops file monitoring.
- **AutoStart:** toggles automatic monitoring at program launch.
- **Loaded Exclusions:** shows the exclusion strings currently in use.

The Last 10 grid contains these columns:

1. Played
2. Length
3. Artist
4. Title
5. Genre
6. SubCategory
7. Track Type
8. Plays

Track details are obtained from the RadioDJ database when a matching database record is available. If the database cannot provide the details, the program still records the track using the information available in the Now Playing text.

<!-- SCREENSHOT: Add a screenshot of the Main tab with several populated rows. Make sure the column headings and newest-first order are visible. -->
<img width="1223" height="776" alt="THLM-Main" src="https://github.com/user-attachments/assets/f592a28c-1f6a-4254-a91c-b42f47650ea6" />

### Track History

The Track History tab displays logged tracks, newest first. Unlike the Last 10 list, this is a persistent history that is restored from the tab-separated data file when the program starts.

The number of rows displayed is controlled by `TrackHistoryMaxRows`. Older entries beyond that display limit remain in the data file; they are not deleted just because they are outside the visible list.

The data-file path is displayed at the bottom of the tab.

<img width="1223" height="776" alt="THLM-TrackHistory" src="https://github.com/user-attachments/assets/ea114e2c-53b0-4675-9b79-53ceae2906fe" />

### About/Help

The About/Help tab contains program information, configuration notes, and usage guidance.

### Settings/INI

The Settings/INI tab provides controls for:

- Selecting one of the four color themes.
- Choosing 1, 2, or 3 display rows per track in the Main tab.
- Choosing 1, 2, or 3 display rows per track in the Track History tab.
- Enabling or disabling hide-to-tray behavior for the Close and Minimize buttons.
- Editing and saving the complete INI file.
- Reloading the INI file from disk, discarding unsaved editor changes.

Changes made in the INI editor are saved to disk with **Save Settings**. The program advises restarting after saving so that configuration changes take effect consistently.

<img width="1223" height="776" alt="THLM-config" src="https://github.com/user-attachments/assets/cd3fe2b5-a4cf-45c2-965a-19d9e552f724" />

## Track grid display options

Both track grids are custom drawn by the program. Each can display a track using 1, 2, or 3 text rows.

- **1 row:** compact display. Text that does not fit is shortened.
- **2 rows:** longer text can wrap onto a second line.
- **3 rows:** provides additional room for long artist, title, genre, or other field values.

The Main and Track History tabs have independent settings, so one can be compact while the other provides more room for text.

The custom grid drawing code is provided by the shared `JRR_TrackGrid.pbi` include, which is also used by RadioDJ_Butler's Statistics tab.

## Track details and database lookup

When a track change is detected, the program queries the RadioDJ `songs` table for the most recently played record. It checks the artist and title against the Now Playing text before accepting the database record.

When a matching record is available, the program fills in the track's duration, artist, title, Genre, SubCategory, track type, and play count.

RadioDJ may take a moment to update its database after a track change. The program retries a lookup when the latest database row does not yet match the Now Playing text. If the database query fails or the lookup cannot be completed, the track is still recorded using the information available from the Now Playing file.

SubCategory and Genre IDs are expanded using names loaded from the RadioDJ database. If an ID cannot be found, a placeholder such as `SubCat_47` or `Genre_92` is used so the ID is not lost.

## Grafana integration

Version 1.23 includes support for producing files used by the author's Grafana setup. This is file-output support; the separate Grafana panel and supporting program are still being developed and are **not included in this public release**.

### Last 10 Played Tracks output

Set `RadioDJTrackHistoryListForGrafana` in the `[Main]` section to the desired output-file path. Whenever a track is added to the history, the program writes a numbered list of the ten most recently played tracks, newest first.

### ON AIR Prometheus file

The program can copy an existing ON AIR Prometheus-format source file to the destination used by the author's Windows monitoring setup whenever the Now Playing track changes.

This behavior uses two environment variables:

| Environment variable | Purpose |
|---|---|
| `JRR_RadioDJ_ToolsFolder` | Base folder containing `RadioDJ_scripts\JackRabbitRadio.prom.ONAIR`. |
| `JRR_temppath` | Base temporary folder. The destination is `Win_Exp_Stats\JackRabbitRadio.prom` beneath this folder. |

Both variables must be set for the ON AIR file copy to be performed. The source file must also exist.

The separate Grafana panel and its supporting program are works in progress. They will be documented and released separately when ready.

## System tray behavior

The program creates a Windows system-tray icon.

- Double-click the tray icon to show and restore the main window.
- Right-click the tray icon to open its menu.
- The tray menu provides commands to show the program, start or stop monitoring, and exit.
- **File > Hide to System Tray** hides the window without stopping monitoring.
- In Settings/INI, enable **Close button (X) hides the window to the system tray** to make the Close button hide rather than exit.
- Enable **Minimize button hides the window to the system tray** to make minimizing hide the window in the tray.
- Use **Exit** from the File menu or tray menu to terminate the program.

When AutoStart is enabled, the program begins monitoring at launch. It starts minimized; if minimize-to-tray is enabled, the window starts hidden in the tray.

## AutoStart

AutoStart can be toggled from the Main tab or configured with the `AutoStart` setting in the `[Main]` section of the INI file.

When enabled, the program loads its configuration and starts monitoring automatically. The window opens minimized (and may be hidden in the tray, depending on the tray setting).

## Debugging and log files

Run the executable with `-DEBUG` to enable more detailed diagnostic logging.

Examples:

```text
RadioDJ_Track_History_List_Maker.exe -DEBUG
```

The program also accepts `/DEBUG` or `DEBUG`.

Errors are logged even when debug mode is not enabled. The log file is named:

```text
RadioDJ_Track_History_List_Maker_error_log.txt
```

It is written in the program folder or, when configured, in the folder specified by the `JRR_logpath` environment variable.

Use debug mode when investigating database lookup problems, track parsing, or unexpected behavior. The additional log detail can help identify whether the issue is related to file paths, database access, or track matching.

## Single-instance protection

The program uses a Windows mutex to prevent multiple copies from running simultaneously. If another instance is already running, the program attempts to bring its window to the foreground instead of starting a second monitor.

## Notes and limitations

- The program depends on the Now Playing file being written in a format it can parse.
- Database-derived details depend on access to the RadioDJ database and the availability of `mysql.exe`.
- If database details cannot be retrieved, the program still records the track, but some columns may be blank or based on the Now Playing text.
- The Track History display is limited by `TrackHistoryMaxRows`; older records remain in the TSV data file.
- The optional Grafana file outputs are included, but the separate Grafana panel and supporting program are not part of this release.
- The program is designed for RadioDJ v2.0.4.8 or newer. Other versions may work but have not all been tested.

## Version history

### v1.22
 - If the INI file does not exist, a starter INI file with default values is now created (instead of showing an error and  ending). A message explains where it was written; edit it on the Settings tab (or in a text editor) to customize.

### v1.23
 - Paths and names with spaces: the MySQL host, user and database arguments are now quoted on the command line; the file paths read from the INI file are trimmed and any surrounding quotes are removed (so "C:\My Folder\file.txt" works with or without quotes); the generated starter INI no longer tells the user to avoid spaces.

### v1.21
- Moved the custom-drawn grid code (cell drawing, text wrapping, row heights, and selection colors) into the shared `JRR_TrackGrid.pbi` include.
- The shared grid include is also used by RadioDJ_Butler's Statistics tab.
- No intended change to the appearance or behavior of this program.

### v1.20
- Added independent row-height settings for the Main and Track History grids using `RowsMain` and `RowsHistory`.
- Existing `RowsPerTrack` settings are used as the initial value for both new settings, then the old setting is removed.

### v1.19
- Changed the track column order to Played, Length, Artist, Title, Genre, SubCategory, Track Type, and Plays.
- Added a 1-, 2-, or 3-row display setting so long text can wrap instead of always being cut off.
- Reworked both grids to use custom drawing, reducing the large number of per-row color operations at startup.
- Kept the track data-file format unchanged in this version.

### v1.18
- Redesigned the interface using four selectable color themes and rounded custom tabs.
- Added minimize-to-tray and close-to-tray behavior, including a tray icon and menu.
- Replaced the simple Last 10 text list with a grid showing Played, Duration, Artist, Title, Genre, Track Type, SubCategory, and PlayCount.
- Added the Track History tab, with a tab-separated data file that preserves logged tracks across restarts.
- Added Grafana-related file output, including the ON AIR Prometheus file copy and the Last 10 list output.
- Fixed several issues: blank window title, SubCategory/Genre loading when AutoStart was disabled, limited database name-map loading, raw Current Track display, AutoStart being reverted by the INI editor, unnecessary repeated UI updates, and titles ending in digits being parsed incorrectly.
- Changed window-size saving so dimensions are saved only in the normal window state rather than on every resize event.

### v1.17
- Changed Grafana output paths to use environment variables and store the resolved paths in program variables.

### v1.16
- Reversed the track display order so the newest track appears first.

### v1.15
- Added writing of the Last 10 Played Tracks list to the file configured by `RadioDJTrackHistoryListForGrafana` whenever a track is added to the history.

### v1.14
- Added updating of the ON AIR Prometheus file for Grafana whenever a track change occurs.

### v1.13
- Fixed restoration of the previous window size after the program was started minimized.

### v1.12
- When AutoStart is enabled, the program opens minimized.

### v1.11
- If one numeric ID is found at the end of the track name, it is treated as the SubCategory ID.
- If two numeric IDs are found, they are treated as SubCategory ID and Genre ID.

### v1.10
- Added the `-DEBUG` command-line flag for optional diagnostic logging.
- Updated the About text and executable search routines.

### v1.09
- Fixed parsing of database data into the lookup map.

### v1.08
- Added additional debugging while working on SubCategory and Genre lookup.

### v1.07
- Improved parsing of SubCategory and Genre IDs when the Now Playing file contains varying amounts of whitespace.

### v1.06
- Added retrieval of SubCategory and Genre names from the database for track-name expansion.

### v1.05
- Added Windows mutex protection to prevent multiple instances.

### v1.04
- Fixed an exclusion-display issue.

### v1.03
- Reduced the Last 10 display area and enlarged the exclusions area.
- Removed the redundant Help menu.

### v1.02
- Fixed exclusion display and added window-size persistence.

### v1.01
- Converted the original single-tab program to a multi-tab interface.
- Added the AutoStart toggle, Settings/INI editor, and About/Help tab.

### v1.00
- Initial version, with all controls on one tab.

## License

See [LICENSE.txt](LICENSE.txt) for the license terms that accompany this release.

## Feedback

For questions, bug reports, or suggestions, use the repository's GitHub Issues page.

RadioDJ forever!
