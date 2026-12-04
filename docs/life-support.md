# Life support research

## Reference crew-day

NASA’s nominal case is an 82 kg crewmember inside the spacecraft with 90 minutes of daily exercise.

| Flow | Direction | Per person per day |
| --- | --- | ---: |
| Oxygen | Consumed | 0.895 kg |
| Potable water | Consumed | 3.217 kg |
| Food solids | Consumed | 0.800 kg |
| Food energy | Consumed | 12.778 MJ |
| Carbon dioxide | Released | 1.085 kg |
| Water from breathing and sweating | Released | 2.946 kg |
| Liquid waste | Released | 1.481 kg |
| Solid waste | Released | 0.133 kg |
| Metabolic heat | Released | 12.426 MJ (~144 W average) |

Waste totals include both water and solids. [NASA BVAD (2022), §3.3.5 and Table 3-31](https://ntrs.nasa.gov/api/citations/20210024855/downloads/BVAD_2.15.22-final.pdf)

## Output composition

### Waste mass

| Stream | Water (g/day) | Dry solids (g/day) | Water by mass |
| --- | ---: | ---: | ---: |
| Liquid waste | 1,420 | 61 | 95.9% |
| Solid waste | 101 | 32 | 75.9% |

[BVAD Table 3-31][bvad]

### Liquid waste solutes

Separate untreated-stream model. Percentages are shares of the modeled solute mass.

| Constituent | g/L of liquid waste | % of contaminants |
| --- | ---: | ---: |
| Urea | 13.400 | 36.2 |
| Sodium chloride | 8.001 | 21.6 |
| Potassium sulfate | 2.632 | 7.1 |
| Potassium chloride | 1.641 | 4.4 |
| Creatinine | 1.504 | 4.1 |
| Ammonium hippurate | 1.250 | 3.4 |
| Magnesium sulfate | 0.783 | 2.1 |
| Ammonium citrate | 0.756 | 2.0 |
| Ammonium glucuronate | 0.663 | 1.8 |
| Potassium bicarbonate | 0.661 | 1.8 |
| Ammonium urate | 0.518 | 1.4 |
| Ammonium lactate | 0.394 | 1.1 |
| Uropepsin (as tyrosine) | 0.381 | 1.0 |
| Creatine | 0.373 | 1.0 |
| Glycine | 0.315 | 0.9 |
| Phenol | 0.292 | 0.8 |
| Ammonium L-glutamate | 0.246 | 0.7 |
| Potassium phosphate | 0.234 | 0.6 |
| Histidine | 0.233 | 0.6 |
| Androsterone | 0.174 | 0.5 |
| 1-Methylhistidine | 0.173 | 0.5 |
| Glucose | 0.156 | 0.4 |
| Imidazole | 0.143 | 0.4 |
| Magnesium carbonate | 0.143 | 0.4 |
| Taurine | 0.138 | 0.4 |
| Ammonium aspartate | 0.135 | 0.4 |
| Cystine | 0.096 | 0.3 |
| Ammonium formate | 0.088 | 0.2 |
| Citrulline | 0.088 | 0.2 |
| Aminoisobutyric acid | 0.084 | 0.2 |
| Threonine | 0.083 | 0.2 |
| Indoxylsulfuric acid | 0.077 | 0.2 |
| Lysine | 0.073 | 0.2 |
| m-Hydroxyhippuric acid | 0.070 | 0.2 |
| p-Hydroxyphenyl-hydroxycrylic acid | 0.070 | 0.2 |
| Inositol | 0.070 | 0.2 |
| Urobilin | 0.063 | 0.2 |
| Calcium phosphate | 0.062 | 0.2 |
| Tyrosine | 0.054 | 0.1 |
| Asparagine | 0.053 | 0.1 |
| Ammonium pyruvate | 0.044 | 0.1 |
| Ammonium oxalate | 0.037 | 0.1 |
| Remaining organics below 50 mg/L each | 0.606 | 1.6 |
| **Total** | **37.057** | **100** |

Putnam's original table specifies ammonium citrate at 0.756 g/L. BVAD lists ammonium nitrate at the same concentration. [Putnam Table II][putnam-model], [BVAD Table 4-25][bvad]

### Additional liquid waste constituents

Putnam reports these ranges separately from the model. The model gives no individual concentrations for the remaining 0.606 g/L.

| Constituent | Reported range (mg/L) |
| --- | ---: |
| Albumin | 7–70 |
| Tryptophan | 5–60 |
| Ketones (as acetone) | 10–50 |
| Serine | 20–50 |
| Alanine | 15–50 |
| Purine bases | 0–50 |
| Guanidinoacetic acid (glycocyamine) | 9–25 and 15–45 |
| Proline | <7–40 |
| Arginine | <7–40 |
| Ascorbic acid | 3–40 |
| Bilirubin | 3–30 |
| Valine | <7–30 |
| Phenylalanine | 6–30 |
| Allantoin | 2–25 |
| Oxoglutaric acid | 13–25 |
| Leucine | 8–25 |
| Isoleucine | 4–22 |
| Urobilinogen | 0–17 |
| Ethanolamine | 3–15 |
| Guanidine | 7–13 |
| Methionine sulfoxide | 0–13 |
| Dehydroascorbic acid | 3–13 |

[Putnam Table I][putnam-ranges], [PubChem synonym entry](https://pubchem.ncbi.nlm.nih.gov/compound/763)

### Solid waste components

Separate 114 g/day reference case. Component values are rounded.

| Component | g/day |
| --- | ---: |
| Free water | 82 |
| Bound water in residue | 11.4 |
| Inorganic matter | 9.5 |
| Fat | 4.5 |
| Protein | 4.5 |
| Cellulose | 1.8 |

[BVAD Table 4-34][bvad]

### Dried solid waste fractions

The sources give independent dry-mass estimates. The ranges do not form a single normalized recipe.

| Fraction | Guyton (%) | Diem & Lentner (%) |
| --- | ---: | ---: |
| Dead bacteria | 30 | 14–30 |
| Fats | 10–20 | ~17 |
| Inorganic matter | 10–20 | ~33 |
| Protein | 2–3 | — |
| Food residue and dried digestive material | 30 | 25–40 |

About one-third of the fats are sterols, chiefly cholesterol. Other identified material includes calcium and iron phosphates, cellulose, muscle fibers, bile pigments, and shed intestinal cells. The report gives no complete compound-level mass balance. [NASA TM-102799, Table 3][waste-fractions]

One returned ISS toilet canister contained 13 deposits and six compaction plates. The reported mean was about 151 g of solid waste per use and 222 g for the complete bag and contents. [NASA ISS toilet study, Tables 1 and 3][iss-toilet]

### Waste elements

Separate freeze-dried samples. Percentages show each element's share of dry mass. Oxygen is estimated by difference. `—` means undetermined.

| Element | Solid waste (%) | Liquid waste residue (%) |
| --- | ---: | ---: |
| Carbon | 41.92 | 17.58 |
| Hydrogen | 6.59 | 4.93 |
| Nitrogen | 8.26 | 21.69 |
| Oxygen | 31.84 | 39.32 |
| Phosphorus | 1.4 | 1.4 |
| Sulfur | — | 1.80 |
| Chlorine | 2.1 | 1.6 |
| Sodium | 1.8 | 6.8 |
| Potassium | 2.8 | 4.2 |
| Calcium | 2.5 | 0.45 |
| Magnesium | 0.66 | 0.21 |
| Silicon | 0.040 | 0.015 |
| Copper | 0.0040 | 0.0019 |
| Boron | 0.0015 | 0.0014 |
| Zinc | 0.027 | 0.0013 |
| Iron | 0.043 | 0.0007 |
| Vanadium | 0.0006 | 0.0004 |
| Manganese | 0.017 | — |

[NASA TM-102799, Table 4][waste-tm]

For separate estimates of daily mineral output by stream, see [Wignarajah et al., Table 5][mineral-partition].

### Metabolic trace gases

| Compound | mg per person per day |
| --- | ---: |
| Methane | 329 |
| Ammonia | 50 |
| Hydrogen | 42 |
| Acetone | 19 |
| Carbon monoxide | 18 |
| Ethanol | 4.3 |
| Benzene | 2.2 |
| Methanol | 0.9 |
| Acetaldehyde | 0.6 |
| Toluene | 0.6 |
| 1-Butanol | 0.5 |
| Formaldehyde | 0.4 |
| Furan | 0.3 |
| Xylenes | 0.2 |
| Dichloromethane | 0.09 |
| Trimethylsilanol | 0 |
| Hexamethylcyclotrisiloxane | 0 |

[BVAD Table 4-3, metabolic column][bvad]

### Moisture and heat

| Output | Per person per day |
| --- | ---: |
| Water vapor | 2.52 kg |
| Liquid sweat | 0.43 kg |
| Sensible heat | 6.308 MJ |
| Latent heat | 6.118 MJ |

[BVAD Tables 3-25 and 3-31][bvad]

### Sweat solids

The two reference datasets report dry matter at 1.05% and 0.65% of whole sweat, respectively. Paired values are for men / women. `—` means unreported.

| Constituent | Webb (% of dry mass) | Diem & Lentner (% of dry mass) |
| --- | ---: | ---: |
| Lactic acid | 24 | 31 |
| Sodium | 16 | 18 / 13 |
| Chloride | 24 | 16 |
| Urea | 3.3 | 11 |
| Amino acids | 4.2 | 7.3 |
| Potassium | 7.0 | 4.5 / 6.0 |
| Mucoproteins | — | 4.6 |
| Sulfate | 1.2 | 1.5 |
| Ammonia | 2.2 | 1.3 |
| Calcium | 0.2 | 1.0 |
| Urocanic acid | — | 0.88 |
| Pyruvic acid | — | 0.61 |
| Reducing substances (as glucose) | 1.9 | 0.46 |
| Magnesium | 0.02 | 0.37 |
| Phosphate | 0.15 | 0.22 |
| Uric acid | 0.02 | 0.12 |
| Creatinine | 0.07 | 0.07 |
| Zinc | — | 0.02 |
| Phenol | 0.05 | — |
| Iron | 0.003 | 0.02 / 0.03 |
| Fluoride | — | 0.02 |

[NASA TM-102799, Table 10][waste-tm]

## Water recovery

See [distillation](processes.md#distillation).

## Gas exchange by activity

| Activity | Hours/day | O₂ used (g/min) | CO₂ released (g/min) |
| --- | ---: | ---: | ---: |
| Sleep | 8 | 0.37 | 0.44 |
| Nominal | 13.5 | 0.59 | 0.69 |
| Aerobic exercise | 0.5 | 3.99 | 5.22 |
| Resistance exercise | 1 | 1.43 | 1.89 |
| Recovery | 1 | 0.59 | 0.69 |

[NASA BVAD (2022), Table 3-24](https://ntrs.nasa.gov/api/citations/20210024855/downloads/BVAD_2.15.22-final.pdf)

## Rules

- Cabin CO₂ partial pressure must average **≤3 mmHg over one hour** during nominal operation. [NASA-STD-3001 Vol. 2, V2 6004](https://www.nasa.gov/reference/6-0-natural-and-induced-environments-vol-2/)
- Evaluate total cabin pressure and inspired oxygen partial pressure together. [NASA-STD-3001 Vol. 2, V2 6003 and V2 6006](https://www.nasa.gov/reference/6-0-natural-and-induced-environments-vol-2/)
- Evaluate temperature and humidity against a shared operating envelope. [NASA-STD-3001 Vol. 2, Fig. 6.2-2](https://www.nasa.gov/reference/6-0-natural-and-induced-environments-vol-2/)
- The daily potable water allowance includes **0.500 kg** for food preparation. Count **0.760 kg** of water already in food and hygiene water separately. [NASA BVAD, §3.3.5](https://ntrs.nasa.gov/api/citations/20210024855/downloads/BVAD_2.15.22-final.pdf)

[bvad]: https://ntrs.nasa.gov/api/citations/20210024855/downloads/BVAD_2.15.22-final.pdf
[waste-tm]: https://ntrs.nasa.gov/api/citations/19900019017/downloads/19900019017.pdf
[waste-fractions]: https://ntrs.nasa.gov/api/citations/19900019017/downloads/19900019017.pdf#page=15
[putnam-ranges]: https://ntrs.nasa.gov/api/citations/19710023044/downloads/19710023044.pdf#page=44
[putnam-model]: https://ntrs.nasa.gov/api/citations/19710023044/downloads/19710023044.pdf#page=45
[mineral-partition]: https://ntrs.nasa.gov/api/citations/20040010359/downloads/20040010359.pdf
[iss-toilet]: https://ntrs.nasa.gov/api/citations/20240004482/downloads/ICES%202024%20070%20Excavation%20of%20Fecal%20Canister.pdf
