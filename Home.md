## Welcome to the Conte-Ecology wiki.

The purpose of this wiki is to provide instructions, style guides, and other information to ensure consistency across the group's repositories and code.

## List of Group Repositories

The following list provides a brief description of each repo in the Conte-Ecology organization. This can also include repos currently located under individual user accounts.

- [Conte-Ecology/home](https://github.com/Conte-Ecology/home): provides guidelines, instructions and workflows for the Conte-Ecology organization.
- [Conte-Ecology/conte-ecology.github.io](https://github.com/Conte-Ecology/conte-ecology.github.io): source code for the [conte-ecology.github.io](conte-ecology.github.io) website.

## SHEDS Application

- [walkerjeffd/conte-web-app](https://github.com/walkerjeffd/conte-web-app/): node.js and angular web application for SHEDS (private)
- [cjennison/shedsModelQueue](https://github.com/cjennison/shedsModelQueue): node.js/kue job queue worker for running models in SHEDS
- [Conte-Ecology/shedsProxy](https://github.com/Conte-Ecology/shedsProxy): node.js reverse proxy for handling sub-domains and routing modules

## SHEDS Modules

- [walkerjeffd/shedsICE](https://github.com/walkerjeffd/shedsICE): Interactive Catchment Explorer (private)
- [HWR-llc/vma](https://github.com/HWR-llc/vma): Values Mapping Application

## Stream Temperature Model

- [Conte-Ecology/conteStreamTemperature](https://github.com/Conte-Ecology/conteStreamTemperature): R package for the Bayesian GLMM analysis of daily stream temperature data
- [Conte-Ecology/conteStreamTemperature_web](https://github.com/Conte-Ecology/conteStreamTemperature_web): scripts for running stream temperature model within SHEDS web application (merged into `conteStreamTemperature_northeast`?)
- [djhocking/Conte_Web_System](https://github.com/djhocking/Conte_Web_System): R scripts for pre-processing raw stream temperature data for SHEDS database, example files (needs to be organized and updated)
- [Conte-Ecology/conteStreamTemperature_northeast](https://github.com/Conte-Ecology/conteStreamTemperature_northeast): application of stream temperature in the northeast
- [Conte-Ecology/conteStreamTemperature_westbrook](https://github.com/Conte-Ecology/conteStreamTemperature_westbrook): application of stream temperature model for West Brook
- [Conte-Ecology/conteStreamTemperature_northernRockies](https://github.com/Conte-Ecology/conteStreamTemperature_northernRockies): application of stream temperature model to Northern Rockies

## Input Datasets

- [Conte-Ecology/basinCharacteristics](https://github.com/Conte-Ecology/basinCharacteristics): R scripts for computing basin characteristics/covariates for stream temperature model
- [Conte-Ecology/spatialAverageDaymet](https://github.com/Conte-Ecology/spatialAverageDaymet): R scripts for processing raw daymet data to compute means across catchments
- [Conte-Ecology/daymetClimateData](https://github.com/Conte-Ecology/daymetClimateData): R scripts for pre-processing daymet data

## Streamflow Model

- [anarosner/conteStreamflow](https://github.com/anarosner/conteStreamflow): R package for streamflow model
- [anarosner/headwaters](https://github.com/anarosner/headwaters): R scripts for processing streamflow data and input data
- [anarosner/headwaters_sdoah](https://github.com/anarosner/headwaters_sdoah): application of streamflow model to Shenandoah National Park