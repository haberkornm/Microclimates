# Microclimates: Microsite Solar Exposure & Fisheye Pipeline

An automated Python and JupyterLab workflow for quantifying microsite solar radiation and canopy/terrain shading from AppSheet field data and 5-photo hemispherical (180° circular fisheye) smartphone photography.  Aspect, slope, lat/long, and 5-habitat photos collected in the field with Google AppSheet application and processes in the microsite_processing_v1.ipynb notebook. Field data used to calculate potential direct incident ratiation (PDIR), a fisheye image from the microsite, sky view factor (SVF), direct site factor (DSF), shading-adjusted PDIR, south arc openness, north sector obstruction, and other microclimate descriptive features.  

![Example stitched 180° circular fisheye images](fisheye_examples.png)

![Example stitched 180° circular fisheye images](Plot_11_QC_overlay.png)

---

## Overview

For each field plot logged in Google Sheets / AppSheet, the pipeline:
1. Pulls plot metadata (GPS coordinates, substrate slope, habitat slope, aspect, and image filenames) from Google Sheets, through your signed-in Google account.
2. Syncs the 5 directional photos (`N_photo`, `E_photo`, `S_photo`, `W_photo`, `Sky_photo`) from Google Drive into local `Plots/Plot_<ID>/` folders.
3. Queries the USGS Elevation Point Query Service (EPQS) for plot elevation (`Elevation_m`).
4. Computes topographic orientation (`Northness`, `Eastness`) and theoretical Potential Direct Incident Radiation (`PDIR_quadrat`, `PDIR_habitat`; McCune & Keon 2002).
5. Aligns the 5 ultrawide photos using features they share, the sun's calculated position, and the rule that sky cannot be below the horizon. Then stitches them into a True-North-aligned 180° circular fisheye (`Plot_<ID>_fisheye_180.png`). Dark grey wedges are directions no photo covered.
6. Segments open sky vs. obstruction to compute **Sky View Factor (`SVF`)**, **Direct Site Factors (`DSF`, `DSF_quadrat`)**, **Shading-Adjusted PDIR**, **clear-sky direct sun energy (`Beam_quadrat`)**, **South Arc Openness**, and **North Sector Obstruction**, saving a diagnostic QC overlay (`Plot_<ID>_QC_overlay.png`), the fisheye with solstice sun tracks (`Plot_<ID>_sun_tracks.png`), the full CSV (`field_data_processed.csv`, local only) and a shareable CSV (`field_data_public.csv`).

---

## Setup

1. Create an environment and install the packages: `python -m venv .venv`, activate it, then `pip install -r requirements.txt`.
2. Copy `config.example.json` to `config.json` and fill it in:
   - `sheet_id`: the ID in your Google Sheet's URL. The first tab is used.
   - `private_plots`: plot IDs to leave out of the public CSV and notebook images.
   - `offline`: `true` reuses `field_data_raw.csv` and local photos without contacting Google.
   - `blocked_areas`: optional outlines of solid objects lost in sun glare, as `{"plot ID": [[[azimuth, elevation], ...]]}` in degrees.
   - `photo_direction_corrections`: optional degrees clockwise to turn a plot's photos when the compass was off, as `{"plot ID": degrees}`. For example, use `10` if a compass was not set for a declination of 10° east. It is ignored when a photo shows the sun, which already sets the direction, and it does not change `aspect`.
   - `sun_hidden_photos`: optional photos where plants or rock hide the sun, as `{"plot ID": ["E"]}`. Use it when another photo shows the sun but the compass correction was dropped because of the hidden one. Delete the plot's `Plot_<ID>_alignment.json` after changing it.
   - `compass_declination_deg`: degrees east that magnetic north lies from true north, if `aspect` was measured from magnetic north (9.8 in central Arizona in 2026). It is added to `aspect` to give `aspect_true`, which all calculations use. Use `0` if the compass was set to true north. It does not turn photos.
   - `true_north_from_plot`: the first plot ID measured with the compass set to true north, so that plot and later ones are not corrected. `null` corrects every plot.
3. Put your Google OAuth client file in the folder as `credentials.json`. The first online run opens a browser to sign in.
4. Set `BASE_DIR` in the notebook if the folder is somewhere else, then run all cells.

## Checking results

- Look at every QC overlay: pink marks what was counted as sky.
- Each plot's alignment is saved in `Plot_<ID>_alignment.json`. Delete it to align again. The first run takes about a minute per plot.
- `REVIEW` in `Processing_Status` means a photo could not be matched to the others or to the sun, so the planned angle was assumed; that the sky photo shows objects but matched no other photo, so they may be turned the wrong way; or that sky detection was uncertain. All overcast plots get it, because overcast mode has only been tried on artificially greyed photos.
- On partly cloudy days, extra rules find grey-blue cloud, dark blue gaps and cloud seen through branches. They are used only when enough of the upper view is cloud, so clear-day plots are unaffected. They have been tested on five thin-cloud plots, so check the pink sky overlay on cloudy days.
- When the sun is visible, its position also corrects the phone's compass error, turning all four horizon photos together. If that would put the sun inside a photo that does not show it, the shared correction is dropped; if the conflict remains, the plot is marked `REVIEW`. When no photo shows the sun, a compass error cannot be detected. `aspect` is corrected only for `compass_declination_deg`, never for other compass error, so check the compass before measuring it.
- `Sun_Checked` is `blocked` where terrain, rock or plants hide the sun, as in a north-facing site with high ground to the south. That is a real feature of the site, not an error: the sun's calculated position falls inside blocked ground. It supports the alignment but cannot fine-tune direction or tilt the way a visible sun (`yes`) does, so hold the phone level and on True North carefully at these sites.

## Study assumptions

- Photos are taken only when vegetation is fully leafed out after rain. Shading therefore describes full leaf-out all year; in dry, leafless periods more sun would get through.
- The fisheye describes shade at the quadrat only. Habitat values (`PDIR_habitat`) use slope and aspect, with no plant or rock shading.
- The lens angle (`LENS_HFOV_DEG`) was fitted to this phone, and photo times are read as Arizona time (`UTC_OFFSET_H`). Change both for another phone or place.
- Exact locations stay in the ignored CSVs. The public CSV rounds coordinates to 2 decimals (about 1 km) and elevation to 10 m.

## Sun strength

- `Beam_quadrat` is the suggested value for comparing plots: clear-sky direct sun energy in MJ/m² per year, combining slope, aspect, shading and how strong the sun is at each time of day.
- Low sun crosses more air, so it is weaker. Air mass follows Kasten & Young (1989, *Applied Optics* 28:4735–4738), as in [pvlib](https://pvlib-python.readthedocs.io/en/stable/_modules/pvlib/atmosphere.html). Beam strength follows the [PVEducation clear-sky formula](https://www.pveducation.org/pvcdrom/properties-of-sunlight/air-mass) with its elevation correction.
- Checked against the independent Ineichen–Perez model in pvlib for four unshaded slopes: yearly energy agreed within 3%. Winter came out 8–10% lower and summer 3–5% higher, because the formula uses the same air clarity all year.
- Do not multiply `Beam_*` or `DSF_*_wt` by PDIR. McCune & Keon's PDIR already includes the atmosphere, using clearer mountain air, so the two are on different scales.
- Clouds, monsoon haze and scattered light are not included.
- `Plot_<ID>_sun_tracks.png` shows the sun's path at the summer (orange) and winter (light blue) solstices. The path on every other day lies between them. Lines are solid where the sun reaches the quadrat and dotted where it is blocked. Hours are solar time, so 12p is when the sun is highest, around 12:30 on an Arizona clock. In grey wedges with no photo, solid or dotted is a guess from the surroundings.

---

## Repository Structure

```text
Microclimates/
├── .gitignore                              # Excludes credentials, config, exact-location CSVs, and Plots/
├── readme.md                               # Setup and usage documentation
├── data_dictionary.md                      # Definitions of every CSV column
├── requirements.txt                        # Python packages
├── config.example.json                     # Template for config.json
├── field_data_public.csv                   # Shareable results with rounded locations
├── fisheye_photo_field_reference_card.md   # Printable 1-page field photography guide
├── microsite_processing_v1.ipynb           # Main JupyterLab batch processing notebook
├── config.json                             # [Ignored by Git] Sheet ID, private plots, offline switch
├── field_data_raw.csv                      # [Ignored by Git] Sheet export with exact coordinates
├── field_data_processed.csv                # [Ignored by Git] Full results with exact coordinates
├── credentials.json                        # [Ignored by Git] Google Cloud OAuth client secret
├── token.json                              # [Ignored by Git] Auto-generated OAuth user token
└── Plots/                                  # [Ignored by Git] Local plot photos & QC outputs
    └── Plot_1/
        ├── 1.N_photo...jpg
        ├── ...
        ├── Plot_1_fisheye_180.png
        └── Plot_1_QC_overlay.png
```

