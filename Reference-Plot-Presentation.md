# Plot Presentation

Plot Presentation is the artist-facing visual layer for UI2 Plotly outputs. It does not change scientific data, units, titles, axes, output ids, runtime events, completion, or reattachment. Those responsibilities remain governed by [SASSIE-web plot generation and Plotly output](Reference-Plotly) and [ehb54/zazzie#184](https://github.com/ehb54/zazzie/issues/184).

## Who edits what

Artists edit `plot_presentations/*.yaml`. They choose colors, line widths and styles, marker shapes and sizes, fonts, backgrounds, grids, and legends. Views choose where a result appears and map its scientific series identities to named presentation styles. Drivers provide the science and stable series identities, but never visual styling.

Avoid width, height, pixel margins, subplot coordinates, and manual label placement in presentation files. Those are responsive layout concerns owned by UI2 and the module view.

## SASSIE house style

Start with the SASSIE-wide template. It supplies a small palette and reusable styles; named colors such as `primary` resolve through the palette.

```yaml
sassie:
  font: {family: "system-ui, sans-serif", title_size: 18, label_size: 14, tick_size: 12}
  background: {page: panel, plot: panel}
  grid: {appearance: subtle, width: 1}
  legend: {background: translucent, border: subtle, font_size: 12}
  styles:
    primary_curve: {color: primary, line_width: 4, line_style: solid}
    reference_curve: {color: reference, line_width: 2, line_style: solid}
    experimental_points: {color: experimental, marker: circle, marker_size: 7}
    context_curve: {color: context, line_width: 1, opacity: 0.42, legend: hidden}
    context_points: {color: context, marker: circle, marker_size: 5, opacity: 0.45, legend: hidden}
    residual_curve: {color: residual, line_width: 3, line_style: solid}
```

The UI2 theme remains responsible for accessible panel, text, grid, and translucent-legend colors. Use semantic palette names rather than adding fixed background colors unless contrast has been checked in every supported theme and exported image.

## MMC example

Give MMC’s plots a clear, consistent visual identity. Starting from the SASSIE-wide house style, choose colors, line widths and styles, marker shapes and sizes, fonts, backgrounds, grids, and legends. Make experimental data, accepted structures, averages, residuals, and P(r) curves easy to distinguish without overwhelming the science.

```yaml
monomer_monte_carlo:
  inherits: sassie
  styles:
    accepted_structures: {color: accepted, line_width: 3, marker: circle, marker_size: 7}
    new_cells: {color: experimental, marker: diamond, marker_size: 7}
    representative_iq_average: {color: primary, line_width: 5}
    representative_pr_average: {color: secondary, line_width: 4}
```

The MMC view maps scientific roles such as `accepted_structures`, `experimental_data`, and `representative_iq_average` to these named styles. An artist changes the YAML; they do not edit the driver or the view.

## Supported properties

At profile level: `font`, `background`, `grid`, `legend`, `palette`, and `styles`. A style may use `color`, `opacity`, `line_width`, `line_style`, `marker`, `marker_size`, and `legend`. `legend` may be `hidden` or `shown`.

Profiles may use `inherits` to build module character on top of the SASSIE house style. The compiler rejects unsupported and geometry-like style keys before it writes the UI2 presentation registry.

## Applying a presentation

Run this from the SASSIE-web application checkout after editing a YAML file:

```bash
/Users/curtisj/anaconda3/bin/python tools/build_plot_presentations.py
```

This produces `ui2/add/js/plot-presentations.js`, the generated UI2 asset. Commit both the authored YAML and the generated asset. UI2 merges its normal theme, the inherited profile, and the selected series style when rendering a live, completed, or reattached Plotly figure.

The implementation and rollout are tracked by [ehb54/zazzie#203](https://github.com/ehb54/zazzie/issues/203).
