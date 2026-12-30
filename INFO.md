# Midnight Theme

[![Lint](https://github.com/home-assistant-community-themes/midnight/actions/workflows/lint.yml/badge.svg?branch=master)](https://github.com/home-assistant-community-themes/midnight/actions/workflows/lint.yml)
[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/custom-components/hacs)

> The Midnight Theme by Marcel Hoffs

## Screenshots

### Home

![Theme - Overview](./docs/demo_midnight.png)

### Profile

![Theme - Profile](./docs/profile_midnight.png)

## Installation

1. Add the following code to your `configuration.yaml` file (reboot required).

```yaml
frontend:
  ... # your configuration.
  themes: !include_dir_merge_named themes
  ... # your configuration.
```

2. Go to the Community Store.
3. Search for `Midnight`.
4. Navigate to `Midnight` theme.
5. Press `Install`.
6. Go to services and trigger the `frontend.reload_themes` service.
