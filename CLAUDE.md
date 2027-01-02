# Microclimates

Bryophyte microsite study. `microsite_processing_v1.ipynb` turns AppSheet field data and 5 phone photos per plot into fisheye images and sun/shade metrics. See `readme.md` for setup and settings, and `data_dictionary.md` for every column.

## Study rules

- The field technique and equipment are still being developed. Existing plots will not be re-measured; only new plots are added. Do not suggest re-measuring; suggest improvements for future plots instead.
- Photos and data are collected only at full leaf-out after rain. Do not suggest seasonal comparisons or leafless re-photography.
- The fisheye describes shade at the quadrat only. Never compute shading metrics for the habitat; `PDIR_habitat` uses slope and aspect only.
- Sun blocked by terrain is a real site feature, not a data fault.
- Never edit field readings or the Google Sheet. Put corrections in settings or new columns, such as `aspect_true`.

## Privacy

- Never commit or print in notebook output: exact coordinates, the Sheet ID, sign-in files, or plots listed in `private_plots`.
- These stay out of Git: `config.json`, `credentials.json`, `token.json`, `field_data_raw.csv`, `field_data_processed.csv`, `Plots/`, `baseline/`.
- Do not send exact coordinates to outside services, except the notebook's existing USGS elevation lookup.

## When new data arrives

"Process new data" means the Google Sheet and Drive, which the notebook downloads from.

1. Compare the live sheet with `field_data_raw.csv`: new plots, changed rows, changed photo names.
2. Ask whether the compass was on true north for the new plots (see Compass).
3. Keep copies of the current processed and public CSVs to compare against.
4. Run with `.venv`. Execute the notebook to a temporary copy, and replace the original only after the checks pass:
   `.venv/Scripts/python.exe -m nbconvert --to notebook --execute microsite_processing_v1.ipynb --output-dir <temp folder> --output run.ipynb`
   A full run takes several minutes, so run it in the background. It also rewrites the CSVs and plot images in the project.
5. Check that each new photo is complete. A JPEG must end in bytes `FFD9`; "Premature end of JPEG file" means the upload was cut off, so ask for it again.
6. Look at the `QC_overlay` and `sun_tracks` images of every new plot, even if its status is `OK`.
7. Confirm results for existing plots did not change, unless the change was intended.
8. Save the raw and processed CSVs to `baseline/exact_coordinates_<date>/`.
9. Report what changed and any `REVIEW` plots. Commit and push only when asked.

## Alignment

- Each plot's alignment is saved in `Plots/Plot_<ID>/Plot_<ID>_alignment.json` and reused. Delete it only to align that plot again. Some older plots were aligned by earlier code, so re-aligning them will change their results.
- Prefer a per-plot setting in `config.json` to changing a general rule for one unusual plot. Test any rule change on all plots.
- If photos will not match each other, compare distant ridges with a nearby plot whose direction is set by the sun. This is how Plot 28 was checked.

## Compass

- Plots 1-29: photos and `aspect` used a compass set to magnetic north. `compass_declination_deg` (9.8) corrects `aspect` only, not photos.
- Once plots are measured on true north, set `true_north_from_plot` to the first one.

## Known problems

- Plots 14, 16, 17, 18, 20, 21: the sun shows the compass was 27-67 degrees off in the S photo. Photos are corrected, but `aspect` may be wrong, so treat values that depend on it as uncertain.
- Plots 2, 3, 4, 15, 19, 22: no sun to confirm photo direction. SVF is reliable; `Beam_quadrat` is uncertain, most of all at Plots 3 and 4.
- Plot 28: stays `REVIEW` because N, E and W do not match each other. Direction was checked by hand and may be a few degrees out.
