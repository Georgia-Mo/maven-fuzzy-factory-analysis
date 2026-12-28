# Deneb visuals

These two [Vega specifications](https://deneb.guide/docs/dataset) use the Power BI data model in the [report](../maven_dashboard.pbix). To inspect a visual in Deneb, choose Vega, add the fields below to Values and paste the JSON into the Specification editor. Use the field names as displayed in the visual. Power BI supplies the rows through `dataset`.

## [Monthly trend](monthly_trend.json)

The Overview chart uses one row per month. Add `month_start` as a date, `Metric` as the selected KPI name, `MFF Selected Value` as its numeric measure and `MFF Trend Title` as the dynamic heading. Use the date field directly without a date hierarchy. The calendar runs from April 2012 through February 2015. Months without observations break the trend line.

## [Device funnel](device_funnel.json)

Use `stage`, `device_type` and `sessions` from the funnel stage table. The specification also accepts `Sum of sessions`. Supply one count per device and stage, covering both devices and all seven stages from landing to purchase.

Select **Full funnel** to compare each stage with all starting sessions on that device. Select **Step conversion** to compare the share that reached the next stage. Select a row to see its counts and drop-off rates.

The adjusted odds ratio in the explanatory text is a fixed full-period result from the [GEE notebook](../../python/01_device_gee_analysis.ipynb). If the data changes, rerun the model and update that text. The funnel counts alone cannot reproduce the model.
