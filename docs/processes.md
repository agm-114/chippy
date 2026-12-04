# Process rules

## Shared accounting

- Each material stream carries mass, composition, phase, temperature, and pressure. Each machine tracks its electricity use and the heat it exchanges with other equipment or the environment.
- Conserve mass by constituent. Removed solvent goes to the recovered stream, while retained material stays in the concentrate or residue. Use measured carryover or rejection when a constituent can enter the recovered stream.
- For a batch, track startup, active processing, and shutdown separately. At a constant rate, active time = recovered amount ÷ recovery rate. Use the lowest applicable equipment or material rate limit. Use measured rates where the equipment model lacks enough detail.

## Reverse osmosis

**Equipment.** Feed tank, prefilter or pretreatment, high-pressure pump, membrane module, concentrate valve, and permeate and concentrate outlets. A pressure recovery device can reclaim work from the concentrate.

- **Permeate flow** = membrane area × water permeance × max(0, transmembrane pressure difference − osmotic pressure difference). Recalculate osmotic pressure as the feed concentrates. Use permeance and rejection data for the membrane and feed.
- **Pump electricity** = pump pressure rise × volume pumped ÷ overall pump efficiency. Use pascals and cubic meters for joules. Subtract pressure recovery where installed. Runtime follows permeate flow, subject to feed availability and the membrane's operating limits.
- **Solute concentration in permeate** = feed-side concentration × (1 − rejection fraction) for each solute. Put the remaining solute in the concentrate. Check the output composition against the downstream requirement. Use the feed temperature for both outlets as a first approximation. Account for pump heating or cooling when modeled.

At an assumed 40 bar pump rise, 70% pump efficiency, and 50% volumetric recovery, making 1 L of permeate requires pumping 2 L of feed and uses **3.2 Wh** for pressurization, before pressure recovery or auxiliary loads. The pressure and recovery are example inputs. [Bureau of Reclamation membrane model][ro-membrane]

## Distillation

Evaporate solvent from a liquid feed or wet solid, then condense and collect it. The same model handles ambient-pressure and vacuum operation. Pressure and heat source are independent settings.

**Equipment.** Heated vessel or drying chamber, vapor path, condenser, coolant loop, and condensate receiver. Vacuum operation requires a sealed vessel and a way to maintain reduced pressure and remove noncondensable gases. A hot-air dryer adds a blower and air return or exhaust.

- **Operating conditions.** Use absolute vessel pressure to find the boiling temperature. For a pure liquid, use its saturation curve. Adjust for composition as a solution concentrates. A hot-air dryer can evaporate below boiling while the solvent's partial pressure in the air is below its equilibrium vapor pressure at the material surface.
- **Evaporator heat** = heat to warm the feed and equipment + mass evaporated × latent heat + heat losses. Limit the recovery rate by the heat available for evaporation, the rate at which the feed releases solvent, and the condenser's capacity. For wet solids, use a measured or modeled moisture release rate.
- **Condenser heat** = mass condensed × (inlet vapor enthalpy − outlet liquid enthalpy). For saturated vapor, this covers condensation plus any subsequent liquid cooling. With only enough cooling to condense the vapor, the liquid leaves near saturation temperature. Further cooling lowers its temperature by extra heat removed ÷ (liquid mass × specific heat). Respect the coolant temperature and the exchanger's heat transfer limit.
- **Outputs.** Track the condensate and the concentrated liquid or solid residue. Stop at the target recovery, maximum concentrate strength, or minimum residual moisture, whichever comes first.

| Heat source | Electrical and thermal accounting |
| --- | --- |
| Resistive heater | Electricity = heat delivered ÷ heater-to-process efficiency. Heat that misses the process goes to the equipment or its surroundings. |
| Heat pump | Electricity = heat delivered ÷ heating coefficient of performance (COP) at the operating temperatures. Heat drawn from the cold source = heat delivered − electricity. If that source is the process condenser, credit the recovered heat once. |

Heat sources can operate together. Add their delivered heat and electricity use, and account separately for auxiliary pumps and blowers. Mechanical vapor compression is a heat pump that uses the process vapor itself. It raises the vapor's condensation temperature so the condenser can heat the evaporator. Send the unrecovered condenser heat to a coolant loop or other sink. [NASA vacuum drying trade study][vacuum-study], [NASA vapor-compression design][vapor-compression]

Pure water boils near **100 °C at 101 kPa** and **60 °C at 20 kPa**. Condensing **1 kg** of saturated vapor at **60 °C** and delivering liquid at **25 °C** removes about **0.696 kWh of heat**. Condensation accounts for **0.655 kWh** and liquid cooling accounts for **0.041 kWh**. [NIST steam tables][steam-tables], [DOE condenser heat balance][condenser-balance], [DOE heat pump guide][heat-pump]

[vacuum-study]: https://ntrs.nasa.gov/citations/20210014791
[vapor-compression]: https://ntrs.nasa.gov/api/citations/20030065890/downloads/20030065890.pdf
[ro-membrane]: https://www.usbr.gov/research/dwpr/reportpdfs/DWPR_Final_Report_R19AC00087.pdf
[steam-tables]: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=906704
[condenser-balance]: https://www.energy.gov/documents/doe-hdbk-1012-92vol1
[heat-pump]: https://betterbuildingssolutioncenter.energy.gov/sites/default/files/attachments/87812.pdf
