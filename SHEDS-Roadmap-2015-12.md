## Roadmap

**12/7/2015**

- [ ] Finish Stream Temp DB (Jeff)
  - Launch v2
  - Add flagging/QAQC
- [ ] SHEDS Homepage (Jeff)
  - Datasets -> Models -> Data Visualizations -> Decision Tools
  - Datasets: stream temp DB, catchment delineation/covariates
  - Models: stream temp model, fish occupancy
  - Viz: ICE (and children)
  - Decision Tools: EBTJV, (culvert crossings, stream temperature remediation, scenario tool)
- [ ] Finish Culvert Crossings (Jason, 12/16 prototype for DOT)
- [ ] ICE Updates (Jeff)
  - Multi-variate Weighted Metric (pop up)
  - Export filtered catchments to SHP and dataset to CSV
  - HUC option to Region Filter
  - Anchor tag to select default agg variable
  - Pop up window (via button beside transparency) shows stream temperature timeseries, overlapping lines for all years, link to stream temp model interface
- [ ] Catchment Downloader (Jeff/Kyle)
  - Pre-staged zip files for catchments and for covariates (HUC2)
  - Clickable map of the regions to download
  - Metadata and Description
- [ ] Stream Temp Database QAQC R Scripts and Process (Kyle/Dan)
  - automated GIS buffer location selector (tidal, impoundment)
  - Dan gives jeff list of flagged locations
- [ ] Finish Stream Temp Model (Matt)
  - Faster daymet fetching
  - Blacklist catchments without predictions (extract from derived metrics dataset)
  - Blacklist locations (Dan provides list)
  - Multi-year overlapping timeseries display (highlight year on mouseover)
- [ ] Update SHEDS with New Catchments
  - Riparian covariates
  - Stream Temp Model
  - Occupancy Model
  - ICE
  - Geoserver
  - Stream Temp DB (featureid of a location)
  - Stream Temp Model Interface


- [ ] App 2: Climate Change and Stream Temperature Model User Interface (Matt/Jeff)
  - Explore Visualizing Uncertainty (Jeff/Matt/Ben)
  - Compute Prediction Uncertainty Metrics (Dan)

