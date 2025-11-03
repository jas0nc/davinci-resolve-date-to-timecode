# davinci-resolve-date-to-timecode
Automatically set start timecodes for multiple video clips in DaVinci Resolve 
based on their creation date metadata. This script processes selected clips 
in the Media Pool and assigns timecode values derived from the "Date Created" 
field, with frames set to 00 for consistency. Useful for organizing and 
synchronizing footage from multiple cameras or sources.

# DaVinci Resolve Batch Timecode Updater

Batch update timecodes of video clips in DaVinci Resolve using their creation date metadata.

## Features
- Updates start timecode (Start TC) for multiple selected clips
- Uses "Date Created" metadata as the source for timecode values
- Frame count set to 00 (not frame-accurate)
- Works with clips selected in the Media Pool

## Requirements
- DaVinci Resolve Studio (scripting API not available in free version)
- macOS, Windows, or Linux
- Python 3.6+

## Installation
1. Save the script to your DaVinci Resolve scripts folder:
   - **macOS:** `/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Scripts/Utility/`
   - **Windows:** `%APPDATA%\Blackmagic Design\DaVinci Resolve\Fusion\Scripts\Utility`
   - **Linux:** `~/.local/share/DaVinciResolve/Fusion/Scripts/Utility`

2. Restart DaVinci Resolve

## Usage
1. Select clips in the Media Pool
2. Go to **Workspace → Scripts → Utility → batch-timecode-updater.py**
3. View results in the console

## Troubleshooting
If you encounter a "ModuleNotFoundError", ensure the sys.path line is present in the script pointing to your DaVinci Resolve modules folder.

## License
MIT
