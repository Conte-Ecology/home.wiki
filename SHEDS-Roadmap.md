This page serves as an internal project management system for the SHEDS team to keep track of major milestones and tasks.

**Team Members:**

- Jeff Walker
- Chris Jennison
- Matt Hodge
- Jason Coombs
- Ben Letcher
- Dan Hocking
- Kyle O'Neil
- Ana Rosner
- Evan Grant
- Rachel Katz

----

# SHEDS Web Application

**Team: Jeff Walker, Chris Jennison, Kyle O'Neil**

- [ ] [Release v0.2](https://github.com/walkerjeffd/conte-web-app/milestones/v0.2%20Release) with updates, bug fixes for database interfaces - JW, CJ

# Databases

## Stream Temperature Database

**Team: Jeff Walker, Chris Jennison, Kyle O'Neil**

- [X] Develop database schema for storing stream temperature data
- [X] Import existing data used for stream temperature model
- [X] Import other model input datasets (catchments, covariates, daymet)

## Fish Database

**Team: Jason Coombs**

- [ ] Get permissions for existing data (PSU database)
- [ ] Import existing EBTJV presence/absence data
- [ ] Develop schema and database for storing fish data based on previous and future work

## EBTJV Assessment

**Team: Jason Coombs**

- [ ] Integrate catchment level assessment into SHEDS

----

# Models

## Stream Temperature Model

**Team: Dan Hocking, Ben Letcher, Kyle O'Neil**

- [X] convert model scripts to R package - DH, KO
- [X] use RStudio to run model on server - DH, JW
- [X] develop job queue system to run model from server - JW, CJ, MH
- [ ] update model scripts to run through job queue - JW, DH
- [ ] develop web interface for viewing model output and calibration - JW, CJ, MH
- [ ] develop web interface for making model predictions - JW, CJ, MH

## Streamflow Model

**Team: Ana Rosner**

- [X] convert model scripts to R package - AR
- [ ] add input data to the database - JW
- [ ] create scripts for running model on server - AR
- [ ] use RStudio to run model on server - JW, AR
- [ ] add streamflow model to job queue - JW
- [ ] develop web interface for performing simulations and making predictions - JW, MH, CJ

## Fish Models

**Team: Ben Letcher, Dan Hocking, Evan Childress**

- [ ] finalize fish occupancy model - DH, BL
- [ ] develop integrated models - EC, DH, BL

## Salamander Models

**Team: Evan Grant, Dan Hocking**

- [ ] develop salamander occupancy model
- [ ] develop integrated models?

## Decision Models

**Team: Rachel Katz, Evan Grant, Matt Hodge**

- [ ] develop spatially explicit online survey for identifying management objectives
- [ ] develop consequence model for each management alternative
- [ ] develop optimization model for each decision maker and the watershed

----

# Model output

**Team: Everyone**

- [ ] Design model output page
- [ ] develop D3 graphs of model output

----

# Decision Support Systems

- [ ] Culvert Prioritization (MADOT)

What other types of decision support systems?