# Midnight Theme

[![Lint](https://github.com/home-assistant-community-themes/midnight/actions/workflows/lint.yml/badge.svg?branch=master)](https://github.com/home-assistant-community-themes/midnight/actions/workflows/lint.yml)
[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/hacs/integration)

> The Midnight Theme by Marcel Hoffs

## Screenshots

### Home

![Theme - Overview](./docs/demo_midnight.png)

### Profile

![Theme - Profile](./docs/profile_midnight.png)

## Installation

Add the following code to your `configuration.yaml` file (reboot required).

```yaml
frontend:
  ... # your configuration.
  themes: !include_dir_merge_named themes
  ... # your configuration.
```

### HACS

1. Go to the Community Store.
2. Search for `Midnight`.
3. Navigate to `Midnight` theme.
4. Press `Install`.
5. Go to services and trigger the `frontend.reload_themes` service.

### Manual

Clone this repository in your existing (or create it) `themes/` folder.

```bash
cd themes/
git clone https://github.com/home-assistant-community-themes/midnight.git
```

Or using submodules:

```bash
cd themes/
git submodule add https://github.com/home-assistant-community-themes/midnight.git
```

## Development

With Docker and Compose installed, run these from this repository:

```bash
docker compose up               # Home Assistant with this theme, at http://localhost:8123
docker compose run --rm lint    # the pull request check
```

Sign in with `dev` / `dev`. Saving `themes/midnight.yaml` updates the open page. The "Theme check" dashboard shows the common cards and controls.

Editors that support [dev containers](https://containers.dev/supporting) can open this repository in the same container.
