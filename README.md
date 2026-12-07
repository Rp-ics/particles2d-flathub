# Particles2D — Flatpak packaging

This repository contains the Flathub packaging for Particles2D, a desktop particle animation app.

- **App ID**: io.github.rpics.Particles2D
- **Upstream source**: (https://rpxgames.win/)
- **PCK source**: The `.pck` file is downloaded from a versioned GitHub Release in the upstream repository.

## Build locally

flatpak run --command=flathub-build org.flatpak.Builder --install io.github.rpics.Particles2D.yml
