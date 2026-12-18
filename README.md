# Saihgupr APT Repository

A Sileo & Zebra compatible APT repository hosted on GitHub Pages that automatically aggregates `.deb` releases from:

- `saihgupr/audiostream`
- `saihgupr/podcast-this`
- `saihgupr/musicremote`
- `saihgupr/remotecompanion`
- `saihgupr/AudioHandoff`

## Setup

1. Create a public GitHub repository named `saihgupr.github.io`.
2. Push this directory to `main`.
3. In the repository's **Settings → Pages**, set **Source** to **GitHub Actions**.
4. Run the **Build and Deploy APT Repo** workflow (or push to `main`).

Once deployed, add `https://saihgupr.github.io` in Sileo or Zebra.
