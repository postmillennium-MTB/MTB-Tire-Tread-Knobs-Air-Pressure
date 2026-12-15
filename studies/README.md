# Studies

Source PDFs for the tire simulator. **Only `applsci-10-03156-v2.pdf` supplies data to the tool** (see `CLAUDE.md`, Model integrity). Everything else is background or cross-check material.

| File | What it is |
|---|---|
| `applsci-10-03156-v2.pdf` | Sadauckas & Dressel (2020), *Characterization and Modelling of Various Sized Mountain Bike Tires and the Effects of Tire Tread Knobs and Inflation Pressure*, Appl. Sci. 10(9), 3156. Open access. **The simulator's data source** (see `CLAUDE.md`, Model integrity). |
| `1-s2.0-S0378475424001460-main.pdf` | Additional reference study (ScienceDirect article). |
| `Dressel 2026 tire study.pdf` | Extended conference abstract, 2026 Science & Cycling Symposium (Quebec). See note below. |

## Note on `Dressel 2026 tire study.pdf`

This two-page PDF is an extended conference abstract. It summarizes a presentation from the 2026 Science & Cycling Symposium in Quebec, and it is the entire published document for this specific 2026 entry. There is no longer full-text manuscript attached to that Journal of Science & Cycling listing.

- **Publication format:** Journal of Science & Cycling Vol. 15, Issue 3 is a special conference proceedings issue where symposium talks and posters are published as short, standalone abstracts (typically 2–4 pages) rather than full-length research articles.
- **Where the full methodology and baseline data live:** The physical test rig, Pacejka Magic Formula modeling, and baseline tire measurements plotted in Figure 1 (the 26×4.0", 27.5×2.8", 29×2.3", and 29×3.0" tires) are published in full in Sadauckas and Dressel's 2020 peer-reviewed paper, "Characterization and Modelling of Various Sized Mountain Bike Tires and the Effects of Tire Tread Knobs and Inflation Pressure" (Applied Sciences, 2020, 10(9), 3156), which is open access.
- **What is new in the 2026 abstract:** It extends that 2020 dataset using linear response surfaces and Boyle's law volume-scaled tire pressures to predict cornering, camber, self-aligning, and twisting-torque stiffnesses for a 32×2.4" mountain bike tire, validated against measured 29×2.4" and 32×2.4" XC tires. No separate full-length journal paper covering the 32×2.4" dataset has been published yet.

## Background literature (added for context, not used as tool data)

Downloaded from the authors' institutional repositories (open access or accepted/preprint manuscripts). Most cover city, cargo or road bicycle tires and motorcycle tires, not knobby MTB tires. None can add an option to the simulator.

### Bicycle tire measurement and Magic Formula fitting

| File | What it is |
|---|---|
| `dellorto2024_vsd_city_cargo_magic_formula.pdf` | Dell'Orto, Mastinu, Happee & Moore (2024), *Measurement of the lateral characteristics and identification of the Magic Formula parameters of city and cargo bicycle tyres*, Vehicle System Dynamics. DOI 10.1080/00423114.2024.2338143. VeTyT indoor rig; lateral force and self-aligning torque at camber -5°, 0°, 5°, with load and pressure varied. The closest published analogue to the 2020 paper's method. |
| `dellorto_dissertation_bicycle_tyre_lateral.pdf` | Dell'Orto, TU Delft dissertation, *Bicycle tyre lateral characteristics and their effect on bicycle dynamics* (253 pages). Test bench, dataset and Magic Formula identification. DOI 10.4233/uuid:dc549b99-0b00-4f24-995b-94a44cbf5caa. |
| `dellorto2023_racing_bicycle_tyres.pdf` | Dell'Orto, Ballo, Mastinu, Gobbi & Magnani (2023), *Racing bicycle tyres: influence on mechanical characteristics of internal pressure, vertical force, speed and temperature*, Eur. J. Mech. A/Solids 100, 105010. DOI 10.1016/j.euromechsol.2023.105010. Includes the rim-stiffness effect on cornering stiffness (relevant to the 22 mm vs 25 mm rim cases in the 2020 paper). |
| `dressel2013_measuring_modeling_bicycle_tires_thesis.pdf` | Dressel (2013), *Measuring and Modeling the Mechanical Properties of Bicycle Tires*, PhD dissertation, University of Wisconsin-Milwaukee (513 pages). Reference [1] of the 2026 abstract. Compared published bicycle tire stiffness data, which seldom agree with each other. Compressed from the 30 MB original (images downsampled) to fit GitHub's 25 MB web-upload limit; text is unchanged. |

### Motorcycle tire models (camber twisting moment, FastBike context)

| File | What it is |
|---|---|
| `bartolozzi_motorcycle_tyre_model_twisting_moment.pdf` | Bartolozzi, Savino & Pierini, *Novel high-fidelity tyre model for motorcycles to be characterised by quasi-static manoeuvres: rationale and numerical validation* (author manuscript compiled July 2021). Treats the camber-induced twisting moment. |
| `bartolozzi_motorcycle_steering_torque.pdf` | Bartolozzi, Savino & Pierini (2024), *Motorcycle steering torque estimation using a simplified front assembly model*, Vehicle System Dynamics 62, 759-784. DOI 10.1080/00423114.2023.2194542. Accepted manuscript. Shows why neglecting camber twisting torque distorts steering torque. |
| `bartolozzi_enhanced_motorcycle_tyre_model.pdf` | Bartolozzi, Massaro, Mottola & Savino (2024), *An enhanced motorcycle tyre model characterised through experimental riding data*, Proc. IMechE Part D. DOI 10.1177/09544070241247239. Submitted preprint. |

### Not downloaded (blocked or not open access)

- Zenodo Magic Formula parameter set for bicycle tires: https://zenodo.org/records/7920415 (download blocked from the build sandbox).
- Pacejka, *Tire and Vehicle Dynamics*, and Cossalter, *Motorcycle Dynamics* (the FastBike reference): books, not freely available.

Copyright stays with the authors and publishers. Check each file's terms before redistributing outside this repository.
