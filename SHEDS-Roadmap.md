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

----

# Databases

## Stream Temperature Database

**Team: Jeff Walker, Chris Jennison, Kyle O'Neil**

Status: the existing daily datasets used for the stream temperature model have loaded into the database

Major Tasks:

- [ ] Incorporate other model input datasets (catchments, covariates, daymet)

## Fish Database

**Team: Jason Coombs**

- [ ] Develop schema for storing fish data based on existing work
- [ ] Import existing data

----

# Models

## Stream Temperature Model

**Team: Dan Hocking, Ben Letcher, Kyle O'Neil**

- [X] convert model scripts to R package - DH, KO
- [ ] stream temperature model interface for reviewing calibration and making predictions - CJ, MH
- [ ] use RStudio to run model on server - DH, JW
- [ ] develop job queue system to run model from server - JW, CJ, MH
- [ ] develop web interface for viewing model output and calibration - JW, CJ, MH
- [ ] develop web interface for making model predictions - JW, CJ, MH

## Streamflow Model

**Team: Ana Rosner**

- [X] convert model scripts to R package - AR
- [ ] add input data to the database - JW
- [ ] create scripts for running model on server - AR
- [ ] use RStudio to run model on server - JW, AR
- [ ] add streamflow model to job queue - JW

## Fish Models

**Team: Ben Letcher, Jason Coombs**

- [ ] develop fish model (?)

----

# Decision Support Systems

- [ ] Culvert Prioritization (MADOT)

What other types of decision support systems?