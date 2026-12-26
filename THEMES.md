# Profile colours

The profile follows each visitor's GitHub theme: the dark images show in dark mode and the light ones in light mode. Every image in `README.md` is a `<picture>` with both versions.

| Used for | Dark | Light |
|---|---|---|
| Card background | `1A0B12` | `FFF5F7` |
| Titles | `FB7185` | `BE123C` |
| Text | `FCE7F3` | `4C0519` |
| Icons and accents | `F472B6` | `E11D48` |
| Borders | `4C1D2B` | `FBCFE0` |

## Use another accent

1. In `README.md`, replace the title colours (`FB7185` and `BE123C`) with a pair below. This changes the typing text and the stats cards.
2. Change the badge colours in the `img.shields.io` links.
3. In `assets/*-dark.svg` and `assets/*-light.svg`, replace `E11D48` and `F472B6`.

| Accent | Dark | Light |
|---|---|---|
| Rose (current) | `FB7185` | `BE123C` |
| Violet | `A78BFA` | `6D28D9` |
| Emerald | `34D399` | `047857` |
| Sky | `38BDF8` | `0369A1` |

GitHub can cache images for a while. If an old version still shows, rename the file and update its link.
