# Inference Tool — Stage 2 Parameter Configuration

Set the physical and nuisance parameters that the optimiser and sampler may vary.

> ← Back to [[Inference Tool]]

---

## Overview

**Parameter Playground** changes only the trial spectrum. **Prior Configuration** controls the fit. Fix a distance to ask what the wind looks like at that distance. Leave it free and enter an independent measurement to include its uncertainty.

## Availability

| Mode | Access |
| --- | --- |
| Local install | Available after loading an emulator. |
| HuggingFace Space | The Inference Tool is locked. |

## Workflow

1. Check the **Physical Parameters** and **Nuisance Parameters** previews. **Test NLL** evaluates the slider settings with and without the playground's uniform priors.
2. In **Grid Parameters**, use the displayed coordinates. A label such as `log10(Disk.mdot)` calls for a logarithm. Grid priors start uniform over the emulator limits, with the midpoint as the initial value, unless a demonstration supplies an inclination prior.
3. Tick **Fix** and enter the value for any known parameter. Free uniform rows show **Lower** and **Upper**. Normal rows show **Center**, **−2σ** and **+2σ**. Set the endpoints symmetrically. The standard deviation is one quarter of their separation.
4. For a free **Distance (pc)**, enter your measurement and tick **I have entered the target distance and uncertainty** before **Run MLE**.

### Distinguish distance from extinction

Changing **Distance (pc)** in the playground scales every wavelength by the same factor. Line positions and line-to-continuum ratios stay the same. Changing **Av** also changes the slope.

Use independent information for the prior. Taking a visually fitted distance as a prior would use the same spectrum twice.

### Decide what to fix

| What you know | How to enter it |
| --- | --- |
| You want the fit conditional on one value | Tick **Fix** and enter the value in the displayed coordinates. It stays fixed during optimisation and sampling. |
| You have a distance measurement and its uncertainty | Leave distance free. Set **Center** to the measured distance. Enter the distances two standard deviations below and above it. A posterior sample can lie outside those endpoints. |
| You have a range for a uniform row | Set **Lower** and **Upper** within the trained range. For a log₁₀ axis, the prior is uniform in the logarithm. Enter a CV disc accretion rate of 10⁻⁸ M☉ yr⁻¹ as −8. |
| You know the inclination of a new target | A variable inclination starts with a uniform prior. Enter a range or fix a value. The normal inclination rows come from named demonstrations. |
| You have no absolute calibration | In 0.6.0 use a continuum-normalised model to fit line profiles. The default 100 ± 5 pc for an unfamiliar filename is a placeholder. |

### Continuum-divided spectra in 0.6.0

Distance scales the flux and its continuum equally, so the ratio carries no distance information. For a unit multiplier set **Distance (pc)** to **100** and tick **Fix**. Selecting **continuum-normalised** in Stage 1 ticks the box initially but can leave a catalogue distance in the field. If you passed an already divided spectrum through with **linear**, tick the box yourself.

### Flux calibration in the development version

| Observation | Setting and prior |
| --- | --- |
| Absolutely calibrated CV | Select **Absolute**. Enter the distance in pc and the two endpoints at ±2σ, or fix the distance. |
| Absolutely calibrated AGN | Select **Absolute**. Enter **Luminosity distance (Mpc)**. Choose **Log-uniform** for a positive range or **Normal** for a measurement with a **1σ (Mpc)** error. The redshift beneath the distance is a conversion. Supply rest wavelengths and flux density per rest Å. |
| Reliable continuum slope but uncertain brightness | Select **Relative** with a linear or log model. **Relative amplitude** starts at 1 with a log-uniform prior between **Min** (0.01) and **Max** (100). Adjust these bounds for your flux units. |
| Continuum-divided line profiles | Load a continuum-normalised model. Distance stays visible but greyed out. Both optimisation and sampling use a multiplier of 1. |

The five bundled AGN composites default to **Relative**. Each combines many quasars. Its brightness cannot give a distance to one of them.

## Controls

| Nuisance parameter | Initial setting for an observation |
| --- | --- |
| **Av** | 0 mag, uniform from 0 to 2 |
| **Distance (pc)** | Positive normal distribution, 100 ± 5 pc unless listed below. The default endpoints are 90 and 110 pc. |
| **Continuum Tilt (c₁)**, shown as **cheb_1** in the playground | 0, uniform from −0.5 to 0.5 |
| **GP Log Amp (ln)** | Normal with σ = 2.5. The centre is the natural logarithm of the median propagated variance, floored at 10⁻³⁰ before taking logs and rounded to one decimal place. |
| **GP Log Length (ln)** | 4.5, uniform from 1 to 8 |

### Which terms change the spectrum?

- **Av** applies extinction to the model. If you already corrected the data, fix it at zero to avoid a second correction.
- **Continuum Tilt** changes the slope across the band. Fix it at zero to preserve the model slope. Distance rescales the whole spectrum. If all three vary, inspect their joint distribution in Stage 4.
- **GP Log Amp** and **GP Log Length** describe correlated residuals. Raising the amplitude allows more variance. Raising the length extends the correlation across a wider wavelength separation. Fixing both values retains this covariance at those settings. If the amplitude estimate fails, the starting centre is −60 for linear flux and −5 otherwise.

**Enable fixed local covariance kernels (adds 1 MLE pre-fit)** starts off and appears only for observations. Inspect the fit first. If neighbouring pixels have large residuals of the same sign, this option can reduce their influence. If they cover the line you use to constrain the wind, compare the inferred parameters with the option off and on.

For **Test Grid (Validation)**, extinction and distance start fixed at 0 mag and 100 pc.

### Demonstration spectra in 0.6.0

The filename selects the catalogue entry. IX Vel has a normal inclination prior. RW Sex has a uniform prior over the part of its quoted range covered by the grid. The CV grid starts at 30°.

The ± values below give one standard deviation. A fixed-angle emulator has no inclination row.

| Target | Distance (pc) | Inclination |
| --- | ---: | --- |
| IX Vel | 90.36 ± 0.15 | 57 ± 2° |
| RW Sex | 223.12 ± 1.23 | 28–40°, hence 30–40° on the CV grids |
| RW Tri | 306.08 ± 2.09 | 72.5 ± 2.5° |
| UX UMa | 291.95 ± 1.34 | 71 ± 0.6° |
| V3885 Sgr | 128.97 ± 0.57 | 45–70° |
| FeLoBAL and LoBAL composites | 100 ± 0.01 | 70–85°, start 77° |
| non-BAL composite | 100 ± 0.01 | 10–25°, start 17° |
| HiBAL and HiLoBAL composites | 100 ± 0.01 | 10–85°, start 55° |

### Distance and flux scale in 0.6.0

Enter distance in **parsecs**. The AGN composites use 100 pc as a reference. For distance $d$, the model flux scales by $(100/d)^2$. Speculate samples the logarithm of that factor, $s=2\ln(100/d)$. The prior becomes $p(s)=p(d(s))\,d(s)/2$, preserving the probability assigned to each distance interval. Speculate makes the conversion for you.

## Outputs

The playground shows a trial spectrum. The initial sliders cover 0–5 mag for **Av**, 10–1000 pc for **Distance (pc)** and −2 to 2 for **cheb_1**. They start at 0, 100 pc and 0 respectively. The **log_ls** slider starts at 4.5 over 0–15. **log_amp** starts at the noise-based centre with a range of ±5, which can expand for an imported fit.

The playground band around the model has half-width $\sqrt{\exp(\mathtt{log\_amp})}$. It shows the global GP amplitude alone. Changing **log_ls** changes the correlations used by **Test NLL**, so the score can change while that band stays the same. Use the residual panel after fitting to inspect the full uncertainty.

The prior table supplies the fixed values and distributions for [[Inference Tool — Stage 3 MLE]].

## Troubleshooting

Check the table again after changing the spectrum, wavelength interval or transform. Confirm a free **Distance (pc)** even for a bundled observation. In the **development version** only a free CV distance needs this confirmation.

## References

[[Grid Inspector — Available Grids]] · [[Inference Tool — Stage 1 Setup & Data Loading]] · [[Quick Fit — Stage 3 Inference]]
