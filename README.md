# SPC study of semiconductor line width (NIST/SEMATECH case study)

A self-directed statistical process control (SPC) study in Python, using a public dataset from the NIST/SEMATECH e-Handbook of Statistical Methods.

## Question

Is the lithography line-width process stable, where does its variation come from (cassette, wafer or site), and which control chart should be used to monitor it?

## Data

- Source: [NIST/SEMATECH e-Handbook, Lithography Process case study](https://itl.nist.gov/div898/handbook/pmc/section6/pmc611.htm)
- 450 readings: line width at 5 sites per wafer (Top, Left, Center, Right, Bottom), 3 wafers per cassette, 30 cassettes in run order.
- The raw width column is analysed, as in NIST's own study. Units are not stated in the source.

## Hypothesis (written before the analysis)

Cassette-to-cassette variation will be largest, because cassettes differ in raw-material lots and processing conditions.

## Method

1. Run chart and box plots by site and by cassette (exploration).
2. Variance split by level: cassette, wafer within cassette, site within wafer.
3. Three control charts on the same data, to show how the choice of subgroup changes the limits:
   - I-MR chart on all 450 readings
   - X̄–S chart with the wafer as subgroup (5 sites)
   - I-MR chart on the 30 cassette averages
4. Nelson tests 1–3 (point beyond limits, 9 in a row on one side, 6 in a row rising or falling).

## Results

**1. Exploration.** The Top site reads consistently wider and the Center site narrower than the other three. Cassette averages vary widely and are higher later in the run.

![Run chart](figures/run_chart.png)
![Box plot by site](figures/boxplot_by_site.png)
![Box plot by cassette](figures/boxplot_by_cassette.png)

**2. Variance split.**

| Level | Variance | % of total |
|---|---|---|
| Cassette to cassette | 0.265 | 54% |
| Wafer to wafer (within cassette) | 0.050 | 10% |
| Site to site (within wafer) | 0.175 | 36% |

The hypothesis is supported: cassette-to-cassette variation is the largest source. The site effect is also substantial and partly systematic.

**3. Control charts: the choice of subgroup matters.**

| Chart | Points | Limits from | Points outside limits |
|---|---|---|---|
| I-MR, all readings | 450 | neighbouring readings (mostly sites on one wafer) | 25 (5.6%) |
| X̄–S, wafer as subgroup | 90 | spread of the 5 sites inside each wafer | 27 (30%) |
| I-MR, cassette averages | 30 | jumps between neighbouring cassettes | 1 (cassette 27) |

The first two charts take their limits from within-wafer variation, which is smaller than the cassette-to-cassette variation, so their limits are too narrow and they flag many points that are routine cassette variation. On the wafer-subgroup chart, flagged wafers come in whole-cassette blocks (for example, all three wafers of cassettes 3 and 27).

![I-MR chart of cassette averages](figures/imr_cassette_means.png)
![X̄–S chart, wafer subgroup](figures/xbar_s_wafer_subgroup.png)
![I-MR chart, all readings](figures/imr_all_readings.png)

On the cassette-average chart (limits 1.14 to 3.92), only cassette 27 falls outside the limits. The moving ranges are all within their limit. The last eight cassettes (23–30) all sit above the centre line, one short of the nine-point rule, which suggests a possible upward shift that should be watched.

**4. Capability.** In progress.

## Recommendation

- Monitor the process with an I-MR chart of **cassette averages**, whose limits match the largest source of variation.
- Add an S chart of **within-wafer spread** to watch uniformity across the wafer. It was stable in this data.
- Investigate cassette 27, and watch whether the late upward run continues.

## Limitations

- 30 cassettes give an estimate, not an exact value, of the variance shares.
- Only 3 wafers per cassette were measured.
- The site effect is systematic, so it is not purely random noise.
- The source gives no specification limits, so any capability figures use illustrative limits.

## How to run

```
git clone https://github.com/sagar-arora-materials/spc-lithography-nist.git
cd spc-lithography-nist
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
mkdir data
Invoke-WebRequest -Uri "https://itl.nist.gov/div898/handbook/datasets/LITHOGRA.DAT" -OutFile "data\LITHOGRA.DAT"
```

Then open `01_load_and_explore.ipynb` and run all cells.
