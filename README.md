# E-Bike Battery Range & Cold-Weather Benchmarks (2026)

Structured, public-domain (**CC0-1.0**) cycling physics dataset quantifying real-world e-bike range across **80 battery × terrain × assist scenarios** (360–1,000 Wh), **10 Li-ion cold-weather derating temperature points** (-15 °C to +30 °C), and **4 drivetrain gear-ratio presets**.

- Interactive Physics-Based E-Bike Range & Commute Savings Calculator: **[EBikeRangeLab.com](https://ebikerangelab.com/)**

## Files

| File | Rows | Description |
| --- | ---: | --- |
| [`data/ebike-range-benchmarks-2026.json`](data/ebike-range-benchmarks-2026.json) | 80 + 10 + 4 | Full JSON dataset including physical constants (BMS usable 92%, motor/drivetrain efficiency 78%, CdA 0.58, Crr 0.0065) |
| [`data/ebike-range-benchmarks-2026.csv`](data/ebike-range-benchmarks-2026.csv) | 80 | Real-world Wh/km, range (km/mi), and brochure-claim gap across 5 batteries × 4 terrains × 4 assist modes |
| [`data/ebike-cold-weather-derating-2026.csv`](data/ebike-cold-weather-derating-2026.csv) | 10 | Li-ion usable capacity retention & rolling Tour range from -15 °C to +30 °C (500 Wh & 750 Wh) |
| [`data/ebike-drivetrain-benchmarks-2026.csv`](data/ebike-drivetrain-benchmarks-2026.csv) | 4 | Standard MTB 1×12, Gravel 1×11, Road 2×11, and E-Bike 1×9 gear ranges & max climb grade |

## 2026 Real-World vs. Brochure Range Snapshot (500 Wh, Tour Mode, 20 °C, 98 kg Total)

| Battery | Terrain | Consumption | Real-World Range | Lab Brochure Basis | Gap vs. Brochure |
| --- | --- | ---: | ---: | ---: | ---: |
| 500 Wh | flat (0 m/10 km) | 6.83 Wh/km | 67.3 km (41.8 mi) | 119 km | -43.4% |
| 500 Wh | rolling (120 m/10 km) | 8.57 Wh/km | 53.7 km (33.4 mi) | 119 km | -54.9% |
| 500 Wh | hilly (280 m/10 km) | 11.21 Wh/km | 41 km (25.5 mi) | 119 km | -65.5% |
| 500 Wh | alps (550 m/10 km) | 16.06 Wh/km | 28.6 km (17.8 mi) | 119 km | -76% |

## Citation

```bibtex
@dataset{ebikerangelab_benchmarks_2026,
  title     = {E-Bike Battery Range and Cold-Weather Physics Benchmarks (2026)},
  author    = {{EBikeRangeLab Open Data}},
  year      = {2026},
  url       = {https://ebikerangelab.com/},
  license   = {CC0-1.0}
}
```

## License

Released under **CC0-1.0 Universal (Public Domain Dedication)**. Maintained by [EBikeRangeLab.com](https://ebikerangelab.com/).
