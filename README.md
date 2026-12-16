# Tri-city rail accessibility

Code, derived data and geographic figures for **Rail Network Change and the Geography of Accessibility Gains: Evidence from Guangzhou, Foshan and Dongguan**.

Shuxin JIN and Di WANG. Correspondence to Di WANG (cea_wangd@ujn.edu.cn).

## Reproducing the study

Use the [v1.1.0 baseline](https://github.com/winnieks7/tri-city-rail-accessibility/releases/tag/v1.1.0) together with the [v1.2.0 analysis archive](https://github.com/winnieks7/tri-city-rail-accessibility/releases/tag/v1.2.0). The baseline contains the original event allocations. The second download adds walking and time-decay sensitivity tests, the 2020 construction-order comparison, population scenarios and annual changes in station coverage. It also includes the local gains and losses for P29 and updated figure materials.

1. Start with a clean copy of the **v1.1.0 source code** and run `python3 Codes/release/unpack_data.py` from its root to unpack the four data bundles.
2. For the earlier figure sources, extract `Land_Presentation_v1.1.0.zip` from the same release into the repository root. The [presentation guide](Presentation/Land/README.md) uses the numbering from that version.
3. Download **`Revision_Analysis_Materials.zip`** from the assets of **v1.2.0**. Extract its contents into the same working copy, preserving paths. The automatic source archives on the release page do not contain this attachment.
4. Follow `README_REVISION.md` in the extracted archive. It lists the Python 3.12 dependencies and the commands for regenerating summary tables from saved results. Use a separate working copy for any regeneration.

The SHA-256 digest of `Revision_Analysis_Materials.zip` is `4713ee061edfcaef8de9bbcfd57f9f043da5aad9fb803da52e2dde59dbe04231`. Its `REVISION_FILE_MANIFEST.json` records the checksums of the 145 accompanying files. Source details for the additional population and transport data appear in `Data/metadata/revision_land_r1/source_links.md`.

The new figure files cover Figures 1, 3, 5 and 6 and Supplementary Figures S1–S3 and S8. Figure numbers in the older guides refer to their respective versions. Map regeneration requires separately obtained GADM boundaries.

## What the study measures

The study allocates annual standardised accessibility change among 29 rail-event packages using exact within-year, cell-level Shapley values. It distinguishes total population opportunity, opportunity outside the origin municipality, and 15-minute walking access to an active station. Guangzhou, Foshan and Dongguan are the origin cities; the destination inventory covers nine mainland Greater Bay Area cities.

The reference analysis uses a fixed 2023 WorldPop opportunity surface, fixed geometry inputs and common service parameters. It measures potential accessibility under standardised travel assumptions. There are 50,607 valid origins and 265 missing-snap origins. The 2017 baseline and seven event years comprise 196 within-year coalition states.

## Repository contents

- `Codes/`: analysis, preprocessing, acquisition, replay and numerical-check scripts, with frozen configurations.
- `DataBundles/`: four ZIP files containing numerical outputs, frozen routing inputs and rendered figures. Extract them **into the repository root** before running the scripts.
- `Data/metadata/`: source URLs, versions and processing provenance. Raw third-party products and archived source webpages are not uploaded.
- `Results/`: machine-readable tables, figure source values and selected numerical records.
- `Figures/transport/source/`: legacy figure generators and editable Graphviz source. Legacy SVG/PDF figures are in `DataBundles/figures-and-table-binaries.zip`, preserving their `Figures/transport/` paths. The v1.1.0 figure sources are under `Presentation/Land/`.
- `Environment/`: recorded dependency versions and system tools.
- `Docs/`: reproduction instructions, variables, provenance and licensing boundaries.
- `FILE_MANIFEST.csv`: original and public-copy hashes for the curated source files. Data-file entries refer to files inside the bundles.

## Reproducing the baseline summaries

```bash
git clone --branch v1.1.0 --single-branch https://github.com/winnieks7/tri-city-rail-accessibility.git
cd tri-city-rail-accessibility
python3 Codes/release/unpack_data.py
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r Environment/requirements-lock.txt
python Codes/manuscript/replay_transport_d_derived_results.py --output-dir Reproduced/derived
```

The final command reconstructs summaries from retained cell outputs. It does **not** rerun routing or Shapley attribution, and refuses an existing nonempty output directory. See [reproduction instructions](Docs/REPRODUCING.md) before attempting any other run. The recorded lockfile describes the original environment; installing the complete lockfile on every platform has not been independently tested.

The public-copy derived-summary replay passed on 17 September 2026. The maximum event/stratum difference from retained reference summaries was approximately `1.82e-12`; see `Docs/DERIVED_REPLAY_RECEIPT.json`. This checks summaries, not a full routing/Shapley regeneration.

The baseline archive retains annual endpoint surfaces, event allocations, summaries and consistency diagnostics. The extra scenario files in the v1.2.0 attachment also include coalition values for the sensitivity analyses.

## Legacy paper-to-file mapping (17 September 2026)

| Manuscript element | Source file or generator |
| --- | --- |
| Figure 1 | `gen_fig0_workflow_schematic.py`, `fig0_workflow_graphviz_revised.dot` |
| Figure 2 | `gen_fig1_tri_city_network_evolution.py` |
| Figure 3 | `gen_fig2_accessibility_change_maps.py` |
| Figure 4 | `gen_fig3_project_rank_matrix.py` |
| Figure 5 | `gen_fig4_project_spatial_footprints.py` |
| Figure 6 | `gen_fig5_coverage_margin_decomposition.py` |
| Figure 7 | `gen_fig6_sensitivity_comparisons.py` |
| Figures A1–A6 | `gen_figs1_...py` through `gen_figs6_...py` |
| Appendix E, 29 event plates | `gen_figs7_event_detail_atlas.py` |
| Event results | `Results/tables/transport_d_project_summary.csv` |
| Event sources and dates | `Results/tables/transport_d_event_source_topology_ledger.csv` |
| Coverage-stratum decomposition | `Results/tables/transport_d_event_stratum_summary.csv` |

Generators are under `Figures/transport/source/`. Map regeneration requires separately acquired GADM boundaries; they are not bundled. The figure files correspond to the 17 September 2026 manuscript presentation, including percentage-point units in Figure 7.

## Data sources and permissions

Contains information derived from **© OpenStreetMap contributors**, distributed under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). WorldPop population inputs require CC BY 4.0 attribution. Water-mask source: EC JRC/Google, Global Surface Water v1.4. Administrative assignment and map boundaries use GADM 4.1.

GADM boundary datasets are **not redistributed**. The supplied grid consists of regular analytical squares, not clipped administrative polygons. Obtain GADM from its provider subject to its terms. See [data sources](Docs/DATA_SOURCES.md) and [licensing scope](LICENSES.md). Open licensing of our code does not override upstream database rights.

## Citation and version

Please cite Shuxin JIN and Di WANG, the study title and the releases used. See `CITATION.cff`. The initial materials are preserved at `v1.0.0`. Release `v1.1.0` adds the baseline Land figure collection. Release `v1.2.0` supplies the extended analyses and revised figures as a separate download.

## License

Original software is MIT licensed. Original documentation and independently licensable research results are CC BY 4.0. Third-party and derived database rights remain applicable as described in `LICENSES.md`; the numerical data bundles are **not** blanket MIT-licensed datasets.
