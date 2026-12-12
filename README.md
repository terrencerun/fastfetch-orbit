# Orbit for Fastfetch

A small planet for a split terminal. Orbit uses **14 columns and 6 lines** of plain ASCII. The sample runs locally, with no extra fonts, scripts or sign-up.

```text
    .----.       OS: Windows 11
  .'  ()  '.     Kernel: WIN32_NT
 /          \    Shell: PowerShell
=|==  ()  ==|=   Terminal: Windows Terminal
  '.______.'
      *
```

The system information above is illustrative. Fastfetch will show values from your computer.

## Try it without editing your settings

Install [Fastfetch](https://github.com/fastfetch-cli/fastfetch), then [download the sample ZIP](https://github.com/terrencerun/fastfetch-orbit/archive/refs/heads/main.zip) and extract it. Open a terminal in the directory that contains this README.

**Use the logo with your existing modules**

```sh
fastfetch --logo-type file-raw --logo ./logos/orbit.txt
```

**Preview the bundled four-module layout**

```sh
fastfetch --config ./configs/orbit.jsonc
```

Run `fastfetch` normally to go back to your default setup. The commands above do not change your configuration.

## Keep the logo

1. Save a backup of your existing `config.jsonc`.
2. Copy `logos/orbit.txt` to a permanent location.
3. Copy just the `logo` object from [the sample](configs/orbit.jsonc) into your own config, replacing an existing logo entry if needed. Keep your modules.
4. Replace the relative path in `source` with the absolute path to the text file. Use forward slashes on Windows, for example `C:/Users/YOUR_NAME/.config/fastfetch/orbit.txt`.

If you see the default logo, start in the directory containing this README and try `fastfetch --config ./configs/orbit.jsonc --show-errors`. If text wraps, allow extra space for the module values and the three columns of padding.

Tested with Fastfetch 2.72.0 on Windows. See the [upstream logo options](https://github.com/fastfetch-cli/fastfetch/wiki/Logo-options) for more settings.

## More terminal art

- [Make your own logo for free](https://asciiart.pro/fastfetch-logo-generator?utm_source=github&utm_medium=referral&utm_campaign=orbit_sample)
- [Read the custom logo setup guide](https://asciiart.pro/guides/how-to-add-custom-logo-to-fastfetch?utm_source=github&utm_medium=referral&utm_campaign=orbit_sample)
- [Preview the optional paid Fastfetch Logo Pack](https://asciiart.pro/resources/fastfetch-logo-pack?utm_source=github&utm_medium=referral&utm_campaign=orbit_sample)

## Usage

Orbit is a free sample from ASCIIART.PRO. You may use and adapt the included artwork and configuration in personal or commercial projects. For standalone resale or redistribution, contact hello@asciiart.pro. Fastfetch is a separate project maintained by its contributors.

