# Configuration Guide

The plugin offers various settings to balance quality and performance. Access them via **Dashboard > Plugins > AI Upscaler Plugin > Settings**.

## General Settings

*   **Enable AI Upscaling**: Globally enables or disables the plugin.
*   **Operating Mode**:
    *   *Real-time*: Upscales on-the-fly during playback (Requires powerful GPU).
    *   *Pre-processing*: Enhances media in the background (Scheduled tasks).

## Model Selection

*   **Model**: Choose the AI architecture.
    *   *Real-ESRGAN (Anime)*: Best for animation.
    *   *Real-ESRGAN (General)*: Balanced for live action content.
    *   *SwinIR*: High quality, slower processing.
*   **Scale Factor**: `2x` or `4x`. (4x requires significantly more VRAM).

## Hardware Acceleration

*   **Device**: Select your GPU (CUDA, DirectML, OpenVINO).
*   **Threads**: Number of CPU threads to use if GPU is unavailable.

## Sidebar & UI

The plugin integrates into the Jellyfin UI:
*   **Sidebar Item**: Quick access to upscaler status and benchmarking console.
*   **Quality Tag**: Optional tag added to media titles (e.g., "[AI 4k]").
