# Same Parts, New Supplier

This repository contains supporting files for *The Math Matters* essay **Same Parts, New Supplier**.

To read the full essay visit [The Math Matters](https://themathmatters.substack.com/).

![Mean and Median](figures/fig_socket_contact.png)

## About the Essay

This essay uses socket contact inner diameter (ID) measurements to evaluate if a business relationship is worth pursuing with a new supplier. Among other topics, the essay:

- Characterizes the underlying causal system that produced the ID measurements using an XmR chart
- Visualizes the relationship between the measurements and the specifications using  a process histogram
- Calculates the binomial point estimate for the fraction nonconforming
- Calculates the performance ratio (Pp)

## Repository Contents

The repository contains a combination of Python code, data, figures, and Excel files.

```
├── README.md
├── data/
│   ├── hydrix-cell-voltage.csv
│   └── socket_contact_measurements.csv
├── equations/
│   ├── EQ_binomial_point_estimate.png
│   ├── EQ_percent_greater_than_calculation.png
│   ├── EQ_performance_ratio_example.png
│   ├── EQ_performance_ratio_formula.png
│   └── EQ_xmr_chart_process_limit_formulas.png
├── excel/
│   └── socket_contact_analysis.xlsx
├── notebooks/
│   └── same_parts_new_supplier.ipynb
└── figures/
    ├── fig_inner_diameter_xmr_chart.png
    ├── fig_kde_annotated.png
    ├── fig_process_behavior_and_capability_chart.png
    ├── fig_process_histogram.png
    ├── fig_socket_contact.png
    ├── fig_same_parts_new_supplier.png
    └── fig_socket_contact_ID_table.png
```