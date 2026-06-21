# Offloading upscaling to a GPU host (HTTP)

> **SSH remote transcoding is deprecated and removed.** Earlier versions offloaded FFmpeg to the container over SSH. The current `docker7` image runs as a non-root `appuser` with **no sshd** and only port `5000` exposed (intentional hardening), and the SSH config/UI was removed from the plugin in **v1.8.3.2**. This page now describes the supported HTTP offload path, which fully replaces it.

If your Jellyfin server runs on a weak box (mini PC, NAS) and you have a separate machine with a GPU, you can offload the AI upscaling to that machine. There is no SSH, no key management, and no wrapper script - the plugin talks to the AI service over plain HTTP.

---

## How it works

```
+----------------------+   HTTP POST /upscale (port 5000)   +----------------------+
|  Jellyfin + plugin   | ---------------------------------> |  AI service (GPU)    |
|  (weak mini PC/NAS)  |                                    |  docker7 container   |
|                      | <--------- upscaled frames ------- |                      |
+----------------------+                                    +----------------------+
```

The plugin extracts frames locally and sends them to the AI service over HTTP; the GPU host upscales them and returns them. The AI service never needs access to your media library - only the models volume.

---

## Step 1 - Desktop (the GPU machine): run the AI service

Run the AI-service container on the machine with the GPU, exposing only port `5000`. Pick the image that matches your GPU:

| GPU | Image |
|-----|-------|
| NVIDIA | `kuscheltier/jellyfin-ai-upscaler:docker7` |
| AMD (ROCm) | `kuscheltier/jellyfin-ai-upscaler:docker7-amd` |
| Intel (Arc / iGPU) | `kuscheltier/jellyfin-ai-upscaler:docker7-intel` |

**Example (NVIDIA):**

```yaml
services:
  ai-upscaler:
    image: kuscheltier/jellyfin-ai-upscaler:docker7
    container_name: jellyfin-ai-upscaler
    restart: unless-stopped
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    ports:
      - "5000:5000"        # AI service API (HTTP) - the only port needed
    volumes:
      - ./ai-models:/app/models   # model weights only; no media mount needed
```

Note what is **no longer here**: no `2222:22` SSH port, and no `./media` / `./transcode` mounts. In the HTTP model the plugin sends frames over the wire, so the service does not need your media library.

---

## Step 2 - Mini PC (Jellyfin + plugin): point at the GPU host

In Jellyfin: **Dashboard -> Plugins -> AI Upscaler -> Settings**, set:

| Setting | Value |
|---------|-------|
| **AI Service URL** | `http://<desktop-ip>:5000` |

That is the entire offload path. Click **Test Connection** - a green result means the plugin reached the GPU host. Frames now go to the desktop, the GPU upscales them, and the results come back over HTTP.

---

## Securing it (optional, recommended when off a trusted LAN)

The AI service is reachable on your LAN between the two machines.

- **Trusted home LAN:** the default (no token) is fine. Set `API_TOKEN=disable` on the container if you want to be explicit.
- **Otherwise:** set a strong `API_TOKEN` env var on the container and paste the **same** value into the plugin's **AI Service API Token** field (or use the **API Tokens** tab to mint named, revocable tokens). A request is accepted only when its `X-Api-Token` matches.

See the [API token guide](https://kuschel-code.github.io/JellyfinUpscalerPlugin/api.html#api-token) for details.

---

## Why SSH was removed

The old model installed an FFmpeg wrapper script on the Jellyfin host that shelled out to `ssh` to run FFmpeg inside the container. That required sshd in the image (root, larger attack surface) plus password-less SSH keys. The image dropped sshd for non-root hardening, and the HTTP service does the same job without any of it. The SSH config fields, the `/Upscaler/ssh/test` endpoint, and the wrapper installer were removed in **v1.8.3.2** (see [#73](https://github.com/Kuschel-code/JellyfinUpscalerPlugin/issues/73)).
