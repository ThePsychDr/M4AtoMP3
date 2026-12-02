# M4AtoMP3

Offline batch converter that walks a folder of `.m4a` files and converts them to `.mp3` (`libmp3lame`, VBR `-qscale:a 2`) with FFmpeg while keeping the original folder structure.

## What it does

- Recursively scans your music directory for `.m4a` files
- Preserves nested artist/album subdirectories in the output folder
- Skips files that have already been converted
- Logs any failed conversions to `conversion_failures.log` in the output folder

## Requirements

- [FFmpeg](https://ffmpeg.org/) installed on `PATH` (or `ffmpeg.exe` next to the script/executable)
- Python 3 (only if running `convert_m4a_to_mp3.py` directly)

## Usage

### Windows executable

1. Download the release from [Releases](https://github.com/ThePsychDr/M4AtoMP3/releases).
2. Run `convert_m4a_to_mp3.exe`.

### Python script

```bash
python convert_m4a_to_mp3.py
```

By default, the script reads `%USERPROFILE%\Music\iTunes\iTunes Media\Music` and writes MP3s to `%USERPROFILE%\Music\ConvertedMP3`. Edit `input_dir` and `output_dir` at the top of `convert_m4a_to_mp3.py` to point at different folders.
