# 10 — Plotting (Tufte)

Based on Edward Tufte's books. Sources: `references/papers.md`.

> Above all else show the data. — Tufte, *The Visual Display of Quantitative Information*

## Tools
- Make figures with **R and ggplot2**, in the shared `plotting` env (`envs/plotting.yaml` in this repo).
- A workflow writes tables (`.tsv`). An experiment makes the figures from those tables, with `src/plot_<what>.R` called from `runall.sh`.
- Use matplotlib only for a QC plot inside a workflow that has no R in its env.
- One script makes one figure. The script follows the R style in 06_coding_style.md.

## 1. Show the data (*The Visual Display of Quantitative Information*)
- **Data-ink ratio.** Most of the ink must show data. Remove each element that does not show data: background fill, panel borders, heavy grid lines, boxes around legends.
- **Erase redundant data-ink.** Do not encode one variable two times (color and facet for the same group) without a reason.
- **No chartjunk.** No 3D, no shadows, no gradients, no hatch patterns, no decorative icons.
- **Graphical integrity.** The size of a visual effect must be proportional to the size of the effect in the data (lie factor = 1).
  - Bars start at zero. If zero is not meaningful, use points, not bars.
  - Use a log scale for ratios and fold changes, and write it in the axis label.
  - Do not use more visual dimensions than the data has (no 2D areas for 1D values, no pie charts).
- **Show the distribution, not only a summary.** Plot every point when n is small (jitter or beeswarm). Add the mean or interval on top. Do not use a bar of means with an error bar ("dynamite plot").
- **Range frame.** The axis line covers only the range of the data (`ggthemes::geom_rangeframe()`). The axis then also shows the minimum and the maximum.
- **High data density.** A good plot shows many numbers in a small space. Do not make a figure for 3 numbers: write them in the text or in a table.

## 2. Micro and macro readings (*Envisioning Information*)
- **Micro/macro.** One figure must show the overall pattern (macro) and each detail (micro). Plot each gene, SNP, or sample, not only the averages. The reader sees the trend first, then each point.
- **Layering and separation.** Put the context in a light, muted layer (light gray, thin lines). Put the focus in a strong layer (one saturated color, larger points). Draw the focus layer last.
- **1 + 1 = 3.** Two strong lines next to each other make a third, false shape between them. Use thin, light grid lines and reference lines, or none.
- **Small multiples.** To compare groups, use the same plot many times with the same axes (`facet_wrap()` with fixed scales). The eye compares the panels directly. Small multiples answer the question "compared to what?".
- **Color.** Use color to label, to measure, or to show a focus. Do not use color only for decoration.
  - Use muted colors for most data, and one strong color for the focus.
  - Use a sequential palette for a continuous variable, and a diverging palette when the data have a meaningful center (0, 1).
  - Do not use a rainbow palette. Use palettes that people with color blindness can read (viridis, Okabe-Ito).
  - Use 6 categorical colors or fewer. With more groups, use small multiples or gray for "other".

## 3. Words and numbers on the plot (*Beautiful Evidence*)
- **Direct labels, not legends.** Write the label next to the line or the group (`geom_text()`, `ggrepel`). Use a legend only if direct labels do not fit.
- **The title says the finding**, not the variables: "Expression of *TP53* decreases in tumors", not "TP53 expression by condition". Put the title in the caption of the paper, not in the PDF, when the figure goes to a paper.
- **Axis labels have units:** "Length (cM)", "Depth (reads)".
- **Document the data in the figure:** n, the source, the statistical test, the threshold. Use `labs(caption = ...)`.
- **Sparklines** are small, word-size plots with no axes. Use them for a trend in a table or in text.

## 4. ggplot2 defaults
- Start from `ggthemes::theme_tufte(base_size = 8, base_family = "sans")` and add `geom_rangeframe()`.
- Set the size of the figure to its final size in the paper. Do not scale it after. One column: `width = 3.5` in. Two columns: `width = 7` in.
- Base text size: 7–9 pt. The text in `geom_text()` is in mm: `size = 8 / .pt`.
- Save as PDF (vector) for papers. Save as PNG with `dpi = 300` for slides.
- Lines: data 0.3–0.5 mm (`linewidth`). Reference lines: 0.25 mm, gray.
- Order categories by a value (`fct_reorder()`), not by alphabetical order.

## Canonical example

```r
#!/usr/bin/env Rscript
# Make an MA plot from differential expression results.
# Every gene is in light gray (macro reading). Significant genes are in red
# and the top genes have a direct label (micro reading).
suppressPackageStartupMessages({
  library(tidyverse)
  library(optparse)
  library(ggthemes)
  library(ggrepel)
})

opts <- parse_args(OptionParser(option_list = list(
  make_option("--input", type = "character", help = "TSV with columns gene, base_mean, log2fc, padj"),
  make_option("--alpha", type = "double", default = 0.05, help = "Cutoff for adjusted p [default %default]"),
  make_option("--n_top", type = "integer", default = 10, help = "Number of genes to label [default %default]"),
  make_option("--out",   type = "character", help = "Output PDF")
)))

res <- read_tsv(opts$input, show_col_types = FALSE) |>
  mutate(significant = !is.na(padj) & padj < opts$alpha)

top <- res |>
  filter(significant) |>
  slice_min(padj, n = opts$n_top)

p <- ggplot(res, aes(x = base_mean, y = log2fc)) +
  geom_hline(yintercept = 0, color = "grey60", linewidth = 0.25) +
  geom_point(data = filter(res, !significant), color = "grey80", size = 0.4, stroke = 0) +
  geom_point(data = filter(res, significant), color = "firebrick", size = 0.6, stroke = 0) +
  geom_text_repel(
    data = top,
    aes(label = gene),
    size = 7 / .pt,
    segment.size = 0.2,
    segment.color = "grey50"
  ) +
  geom_rangeframe(linewidth = 0.3) +
  scale_x_log10(labels = scales::label_comma()) +
  labs(
    x = "Mean of normalized counts (log scale)",
    y = "log2 fold change",
    caption = sprintf(
      "%s genes. Red: adjusted p < %g (n = %s).",
      scales::comma(nrow(res)), opts$alpha, scales::comma(sum(res$significant))
    )
  ) +
  theme_tufte(base_size = 8, base_family = "sans")

ggsave(opts$out, p, width = 3.5, height = 2.6)
```

Call it from `runall.sh`:
```bash
mamba run -n plotting Rscript src/plot_ma.R \
    --input "${SCRATCH}/deseq2/tumor_vs_normal.tsv" \
    --out results/ma_tumor_vs_normal.pdf
```

## Checklist before you show a figure
1. Does each element show data? Remove the elements that do not.
2. Does the figure show each data point, and the overall pattern?
3. Is the size of each effect proportional to the data?
4. Are the focus and the context in different layers?
5. Can direct labels replace the legend?
6. Do the axes have units, and does the caption give n and the source?
7. Is the figure at its final size, with readable text?
