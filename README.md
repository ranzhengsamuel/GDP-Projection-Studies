Main file that contains the analysis: Final Project.ipynb 
# China vs USA GDP, 2000 to 2040

CMSE 801 Final Project, by Ran (Samuel) Zheng (11/30/2025).

**Question:** Will China's real GDP overtake the US before 2040? If so, when? If not, what does the trend look like?

**Short answer:** No. Under the assumptions below, the gap narrows until about 2029 and then widens again.

## Overview

The project uses simple statistical models (linear curve fitting and growth-rate projection) on real GDP data to compare the two economies. It is a pure trend analysis: it does not account for trade wars, geopolitical conflict, pandemics or other shocks, and it compares **real GDP** (not PPP). Only data from 2000 onward is used, because China's growth rate before 2000 is very high from a small base.

## Method

1. **Growth rate comparison.** Fit a linear trend to each country's annual real GDP growth rate over three windows (last 25, 15 and 10 years) and find where the China and US lines cross. The crossing falls between roughly 2028 and 2033, at a growth rate of about 2.5% to 3.1%.
2. **Scenario 1: fit the real GDP gap.** Fit a line to the gap between US real GDP and China's GDP (converted at a fixed 7.1 CNY/USD) and find where it reaches zero, around 2032 to 2033. This turned out to be a poor method, because it ignores that China's growth keeps slowing, so the relationship should not be linear.
3. **Scenario 2 (main model): growth rate projection.** Combine China's three fitted growth lines into one time-weighted line (50% weight on the last 10 years, 30% on 15 years, 20% on 25 years), assume US growth stays at 2.5%, and project both real GDPs year by year to 2040.
4. **Model check.** Use R² to see how well the model fits the historical data.

## Results

- With US inflation removed and the exchange rate fixed at 7.1, the real GDP gap is smallest in **2029**, at about **3.7 trillion USD**. China's GDP is then roughly **86%** of the US figure.
- After 2029 the gap grows again, so China does not overtake the US before 2040 in this model.
- **Goodness of fit:** R² is about 0.52 for the growth rate (2000 to 2024) and about 0.21 for the accumulated GDP. The model is only a rough approximation.

## Limitations

- The weights for the time-weighted average were chosen by judgment, not estimated.
- Growth rates are probably not linear, and many real-world factors are left out.
- Results depend on the fixed 7.1 exchange rate and on assuming 2.5% US growth.

## Files

| File | Description |
|---|---|
| `Final_Project.ipynb` | Full analysis, code and discussion |
| `China and US GDP.csv` | GDP growth rates (World Bank), combined into one file |
| `China and US GDP Nominal.csv` | Nominal GDP, converted GDP and US real GDP (FRED), combined into one file |
| `World economy GDP.png` | Background figure shown in the notebook |

Download these files into the same folder as the notebook before running it.

## How to Run

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn pillow
jupyter notebook Final_Project.ipynb
```

Run the import cell first, then the rest from top to bottom.

## Data Sources

- World Bank, [GDP growth (annual %) - China](https://data.worldbank.org/indicator/NY.GDP.MKTP.KD.ZG?locations=CN)
- FRED, [Real Gross Domestic Product (GDPCA)](https://fred.stlouisfed.org/series/GDPCA)
- [Worldometer, GDP by Country](https://www.worldometers.info/gdp/gdp-by-country/)
- [Statistics Times, US vs China economy](https://statisticstimes.com/economy/united-states-vs-china-economy.php)
- CMSE 801 course data (`GDP_Data.csv`, Day 12)
- Background figure from the Instagram page [fastfinance_official](https://www.instagram.com/fastfinance_official/)

AI assistants (Claude and ChatGPT) were used during the project, as cited in the notebook.
