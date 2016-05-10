## Welcome to the Conte-Ecology wiki.

The purpose of this wiki is to provide instructions, style guides, and other information to ensure consistency across the group's repositories and code.

## List of Group Repositories

The following list provides a brief description of each repo in the Conte-Ecology organization. This can also include repos currently located under individual user accounts.

- [Conte-Ecology/home](https://github.com/Conte-Ecology/home): provides guidelines, instructions and workflows for the Conte-Ecology organization.
- [Conte-Ecology/conte-ecology.github.io](https://github.com/Conte-Ecology/conte-ecology.github.io): source code for the [conte-ecology.github.io](conte-ecology.github.io) website.

## SHEDS Application

- [walkerjeffd/sheds-home](https://github.com/walkerjeffd/sheds-home/): SHEDS homepage viewable at ecosheds.org, static HTML and CSS (private)
- [walkerjeffd/sheds-db](https://github.com/walkerjeffd/sheds-db/): node.js and angular web application for SHEDS database (private)
- [walkerjeffd/sheds-tools](https://github.com/walkerjeffd/sheds-tools/): various scripts and configuration files for running SHEDS (e.g. nginx, pm2, goaccess, backup) (private)

## SHEDS Modules

- [walkerjeffd/sheds-ice](https://github.com/walkerjeffd/sheds-ice): Interactive Catchment Explorer for SHEDS (private)
- [walkerjeffd/ice-champ](https://github.com/walkerjeffd/ice-champ): Interactive Catchment Explorer for Columbia River Habitat and Monitoring Program (CHaMP) (private)
- [walkerjeffd/ice-deerfield](https://github.com/walkerjeffd/ice-deerfield): Interactive Catchment Explorer for the Deerfield River Watershed (private)
- [walkerjeffd/ice-ebtjv](https://github.com/walkerjeffd/ice-ebtjv): Interactive Catchment Explorer for Eastern Brook Trout Joint Venture (EBTJV) (private)
- [walkerjeffd/ice-dsl](https://github.com/walkerjeffd/ice-dsl): Interactive Catchment Explorer for Designing Sustainable Landscapes (DSL) (private)
- [HWR-llc/vma](https://github.com/HWR-llc/vma): Values Mapping Application

## Stream Temperature Model

- [Conte-Ecology/conteStreamTemperature](https://github.com/Conte-Ecology/conteStreamTemperature): R package for the Bayesian GLMM analysis of daily stream temperature data
- [Conte-Ecology/conteStreamTemperature_web](https://github.com/Conte-Ecology/conteStreamTemperature_web): scripts for running stream temperature model within SHEDS web application (merged into `conteStreamTemperature_northeast`?)
- [Conte-Ecology/conteStreamTemperature_northeast](https://github.com/Conte-Ecology/conteStreamTemperature_northeast): application of stream temperature in the northeast
- [Conte-Ecology/conteStreamTemperature_westbrook](https://github.com/Conte-Ecology/conteStreamTemperature_westbrook): application of stream temperature model for West Brook
- [Conte-Ecology/conteStreamTemperature_northernRockies](https://github.com/Conte-Ecology/conteStreamTemperature_northernRockies): application of stream temperature model to Northern Rockies
- [djhocking/Conte_Web_System](https://github.com/djhocking/Conte_Web_System): R scripts for pre-processing raw stream temperature data for SHEDS database, example files (**deprecated**, see `walkerjeffd/sheds-db-data-conversion`)

## Input Datasets

- [Conte-Ecology/basinCharacteristics](https://github.com/Conte-Ecology/basinCharacteristics): R scripts for computing basin characteristics/covariates for stream temperature model
- [Conte-Ecology/spatialAverageDaymet](https://github.com/Conte-Ecology/spatialAverageDaymet): R scripts for processing raw daymet data to compute means across catchments
- [Conte-Ecology/daymetClimateData](https://github.com/Conte-Ecology/daymetClimateData): R scripts for pre-processing daymet data
- [walkerjeffd/sheds-db-data-conversion](https://github.com/walkerjeffd/sheds-db-data-conversion): R scripts for processing raw stream temperature data received from agencies (private)

## Documentation

- [walkerjeffd/sheds-knitr-web](https://github.com/walkerjeffd/sheds-knitr-web): R markdown template for generating SHEDS documentation using github pages

## Streamflow Model

- [anarosner/conteStreamflow](https://github.com/anarosner/conteStreamflow): R package for streamflow model
- [anarosner/headwaters](https://github.com/anarosner/headwaters): R scripts for processing streamflow data and input data
- [anarosner/headwaters_sdoah](https://github.com/anarosner/headwaters_sdoah): application of streamflow model to Shenandoah National Park