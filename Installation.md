# Installation Guide

## Prerequisites

*   **Jellyfin Server**: Version 10.11.0 or newer.
*   **OS**: Windows, Linux (Docker/Native), or macOS.
*   **Hardware**: A dedicated GPU (NVIDIA/AMD/Intel) is highly recommended for real-time performance.

## Method 1: Repository Installation (Recommended)

This method ensures you always receive the latest updates automatically.

1.  Open your Jellyfin Dashboard.
2.  Navigate to **Plugins** > **Repositories**.
3.  Click **Add Repository**.
4.  Enter the following URL:
    ```
    https://raw.githubusercontent.com/Kuschel-code/JellyfinUpscalerPlugin/main/repository-jellyfin.json
    ```
5.  Save the repository.
6.  Go to the **Catalog** tab.
7.  Search for "AI Upscaler Plugin" and install the latest version.
8.  **Restart your Jellyfin Server** to load the plugin.

## Method 2: Manual Installation

1.  Download the latest release ZIP from [GitHub Releases](https://github.com/Kuschel-code/JellyfinUpscalerPlugin/releases).
2.  Extract the ZIP archive.
3.  Navigate to your Jellyfin plugins directory:
    *   **Windows**: `%ProgramData%\Jellyfin\Server\plugins\`
    *   **Linux**: `/var/lib/jellyfin/plugins/`
    *   **Docker**: `/config/plugins/` inside the container.
4.  Create a folder named `JellyfinUpscalerPlugin`.
5.  Copy the extracted DLLs and files into this folder.
6.  Restart Jellyfin.

## Validation

After installation, go to **Dashboard > Plugins**. You should see "AI Upscaler Plugin" listed with status **Active**.
