# Troubleshooting

## Common Issues

### 1. Plugin not appearing in Dashboard
*   Ensure the repository URL is correct.
*   Verify you are running Jellyfin 10.11 or newer.
*   Check Jellyfin logs for "Assembly load" errors.

### 2. Playback buffering / Lag
*   AI upscaling is computationally expensive.
*   Ensure your GPU drivers are up to date.
*   Try switching to a faster model (e.g., *Real-ESRGAN Anime Compact*).
*   Reduce scale factor to 2x.

### 3. "FFmpeg exited with code 1"
*   This usually indicates a filter or driver error.
*   Check the specific error in the logs.
*   Ensure `ffmpeg` has appropriate hardware libraries enabled (e.g., `enable-cuda` or `enable-libtorch`).

### 4. Settings not saving
*   Clear your browser cache.
*   Check if the file permissions in the `plugins/configurations` folder are writable.

## Getting Help

If these steps don't resolve your issue, please [open an issue on GitHub](https://github.com/Kuschel-code/JellyfinUpscalerPlugin/issues) and include:
*   Jellyfin Version
*   Plugin Version
*   GPU Model & Driver Version
*   Log files
