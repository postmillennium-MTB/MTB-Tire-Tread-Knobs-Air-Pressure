# Studies

Source PDFs for the tire simulator. **Only `applsci-10-03156-v2.pdf` supplies data to the tool** (see `CLAUDE.md`, Model integrity). Everything else is background or cross-check material.

All work below belongs to its authors and publishers; they are credited in each entry. Check each file's licence before redistributing outside this repository (licences noted where the PDF states one).

## Core sources

| File | Citation |
|---|---|
| `applsci-10-03156-v2.pdf` | Dressel, A. & Sadauckas, J. (2020). *Characterization and Modelling of Various Sized Mountain Bike Tires and the Effects of Tire Tread Knobs and Inflation Pressure.* Applied Sciences 10(9), 3156. https://doi.org/10.3390/app10093156. Open access. **The simulator's data source.** Authors' affiliations at publication: University of Wisconsin-Milwaukee (Dressel); Harley-Davidson Motor Company (Sadauckas). |
| `Dressel 2026 tire study.pdf` | Sadauckas, J. (Trek Performance Research) & Dressel, A. (University of Wisconsin-Milwaukee) (2026). *Predicting Virtual Mountain Bike Tire Force & Moment Data for a New Combination of Tire Diameter and Width.* Conference abstract, Science and Cycling Symposium, Quebec 2026; Journal of Science and Cycling 15(3), Article 7. CC BY 4.0. See note below. |
| `1-s2.0-S0378475424001460-main.pdf` | Stocco, D., Biral, F. & Bertolazzi, E. (2024). *A physical tire model for real-time simulations.* Mathematics and Computers in Simulation 223, 654-676. https://doi.org/10.1016/j.matcom.2024.04.020. University of Trento. CC BY-NC-ND 4.0. A brush-model tire model for real-time simulation, not specific to bicycles. |

## Note on `Dressel 2026 tire study.pdf`

This two-page PDF is an extended conference abstract. It summarizes a presentation from the 2026 Science & Cycling Symposium in Quebec, and it is the entire published document for this specific 2026 entry. There is no longer full-text manuscript attached to that Journal of Science & Cycling listing.

- **Publication format:** Journal of Science & Cycling Vol. 15, Issue 3 is a special conference proceedings issue where symposium talks and posters are published as short, standalone abstracts (typically 2-4 pages) rather than full-length research articles.
- **Where the full methodology and baseline data live:** The physical test rig, Pacejka Magic Formula modeling, and baseline tire measurements plotted in Figure 1 (the 26x4.0", 27.5x2.8", 29x2.3", and 29x3.0" tires) are published in full in Dressel and Sadauckas's 2020 peer-reviewed paper, "Characterization and Modelling of Various Sized Mountain Bike Tires and the Effects of Tire Tread Knobs and Inflation Pressure" (Applied Sciences, 2020, 10(9), 3156), which is open access.
- **What is new in the 2026 abstract:** It extends that 2020 dataset using linear response surfaces and Boyle's law volume-scaled tire pressures to predict cornering, camber, self-aligning, and twisting-torque stiffnesses for a 32x2.4" mountain bike tire, validated against measured 29x2.4" and 32x2.4" XC tires. No separate full-length journal paper covering the 32x2.4" dataset has been published yet.
- **Pressure scaling:** the abstract says only that pressure is scaled by a ratio of volumes "based on approximate toroidal shapes", citing Macdermid et al. (2015) (see below). It prints no formula, dimensions or coefficient values.
- **Status in the tool:** not implemented, by decision. The 2020 paper measured only four sizes, and the abstract supplies no equations, coefficient values or tire dimensions. Its measured points exist only as dots in Figure 1. Its prediction is a flat (linear) fit through those four tires, checked against two later XC-tread tires whose data the abstract does not tabulate, and the pressure behind each plotted point is not explained. Under the model-integrity rule in `CLAUDE.md`, a 32x2.4" option would be an estimate rather than a measurement. If it is ever added, keep it in a separate "prediction explorer" with its own "predicted" tier, apart from measured results.

## Background literature (context only, not used as tool data)

Downloaded from the authors' institutional or publisher repositories. Most cover city, cargo or road bicycle tires and motorcycle tires, not knobby MTB tires. None can add an option to the simulator.

### Bicycle tire measurement and Magic Formula fitting

| File | Citation |
|---|---|
| `dellorto2024_vsd_city_cargo_magic_formula.pdf` | Dell'Orto, G., Mastinu, G., Happee, R. & Moore, J. K. (2024). *Measurement of the lateral characteristics and identification of the Magic Formula parameters of city and cargo bicycle tyres.* Vehicle System Dynamics. https://doi.org/10.1080/00423114.2024.2338143. VeTyT indoor rig; lateral force and self-aligning torque at camber -5, 0 and 5 deg, with load and pressure varied. The closest published analogue to the 2020 paper's method. |
| `dellorto_dissertation_bicycle_tyre_lateral.pdf` | Dell'Orto, G. (2025). *Bicycle tyre lateral characteristics and their effect on bicycle dynamics.* PhD dissertation, Delft University of Technology (253 pages). https://doi.org/10.4233/uuid:dc549b99-0b00-4f24-995b-94a44cbf5caa |
| `dellorto2023_racing_bicycle_tyres.pdf` | Dell'Orto, G., Ballo, F. M., Mastinu, G., Gobbi, M. & Magnani, G. (2023). *Racing bicycle tyres: influence on mechanical characteristics of internal pressure, vertical force, speed and temperature.* European Journal of Mechanics A/Solids 100, 105010. https://doi.org/10.1016/j.euromechsol.2023.105010. Politecnico di Milano / TU Delft. |
| `dressel2013_measuring_modeling_bicycle_tires_thesis.pdf` | Dressel, A. E. (2013). *Measuring and Modeling the Mechanical Properties of Bicycle Tires.* PhD dissertation, University of Wisconsin-Milwaukee (513 pages). Reference [1] of the 2026 abstract. Compressed from the 30 MB original (images downsampled) to fit GitHub's 25 MB upload limit; text is unchanged. |

### Tire volume and pressure

| File | Citation |
|---|---|
| `macdermid2015_tyre_volume_pressure_impact_attenuation.pdf` | Macdermid, P. W., Miller, M. C., Macdermid, F. M. & Fink, P. W. (2015). *Tyre Volume and Pressure Effects on Impact Attenuation during Mountain Bike Riding.* Shock and Vibration 2015, Article 191075. https://doi.org/10.1155/2015/191075. Massey University. CC BY. Reference [5] of the 2026 abstract. It estimates tire volume from ISO/ETRTO measurements using Pappus's centroid theorem for a torus and scales pressure in proportion (0.666x low, 1.333x high). It does not print the formula or dimensions; it cites Macdermid, Fink & Stannard (2015), *J. Sports Sciences* 33(3), 277-285, for the method. |

### Motorcycle tire models (camber twisting moment, FastBike context)

| File | Citation |
|---|---|
| `bartolozzi_motorcycle_tyre_model_twisting_moment.pdf` | Bartolozzi, M., Savino, G. & Pierini, M. *Novel high-fidelity tyre model for motorcycles to be characterised by quasi-static manoeuvres: rationale and numerical validation.* Author manuscript compiled July 2021, University of Florence. Treats the camber-induced twisting moment. |
| `bartolozzi_motorcycle_steering_torque.pdf` | Bartolozzi, M., Savino, G. & Pierini, M. (2024). *Motorcycle steering torque estimation using a simplified front assembly model: experimental validation and manoeuvrability implications.* Vehicle System Dynamics 62, 759-784. https://doi.org/10.1080/00423114.2023.2194542. Accepted manuscript. |
| `bartolozzi_enhanced_motorcycle_tyre_model.pdf` | Bartolozzi, M., Massaro, M., Mottola, M. & Savino, G. (2024). *An enhanced motorcycle tyre model characterised through experimental riding data.* Proc. IMechE Part D: Journal of Automobile Engineering. https://doi.org/10.1177/09544070241247239. Submitted preprint. |

### Not in the repository

- Zenodo Magic Formula parameter set for bicycle tires: https://zenodo.org/records/7920415 (download blocked from the build sandbox; add manually if wanted).
- Pacejka, H. B., *Tire and Vehicle Dynamics* (2nd ed., 2006, Butterworth-Heinemann), and Cossalter, V., *Motorcycle Dynamics* (the FastBike reference): books, not freely available.
- Macdermid, P. W., Fink, P. W. & Stannard, S. R. (2015), "The influence of tyre characteristics on measures of rolling performance during cross-country mountain biking", *Journal of Sports Sciences* 33(3), 277-285, https://doi.org/10.1080/02640414.2014.942682: the paper Macdermid et al. cite for the tire-volume method. Not open access (paywalled), so it cannot be stored here.
