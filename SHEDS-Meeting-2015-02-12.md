## Meeting goals
Conte lab, 8:30 - 5:00

[Meeting Notes Google Doc](https://docs.google.com/document/d/1R0Ih4Hdgru361NmgBUsjMErt0Bl3nx4fyT_3PqXGaa8/edit?usp=sharing)

By the end of the meeting we would like to have:

1. a list of the database components (what kind of data do we need to store in the database, who is responsible for putting the data together and defining schemas)
2. a list of models (which models will we ultimately be running through sheds, who is developing the models, how will they be run, who the users will be)
3. a list of decision support applications (who are the users and decisions that it will support, who is involved with each one and when do they need to be implemented). 
4. list of releases (e.g. v0.2, 0.3, 0.4, ...) and a clear description of what features each release will contain, when each release will be scheduled, and who is doing what to meet that schedule.
5. a project management workflow for tracking major tasks and milestones
6. Katz added (?) - a conceptual model for developing a spatially explicit web-survey for identifying management objectives/values and range of common management actions across the NE

![SHEDS diagram - mouse over](https://www.lucidchart.com/publicSegments/view/54d50eac-e854-4386-897f-5f5b0a00c396/image.png)

## Day 1 (Feb 12): SHEDS

- introductions, overview of who is doing what, and how it is related/will be integrated with SHEDS
- overview of SHEDS (overall application architecture, database, modularization, release schedules)
- SHEDS roadmap (explain and review [wiki page](https://github.com/Conte-Ecology/home/wiki/SHEDS-Roadmap), this can be updated throughout the day)
- project management discussion (github issues and milestones) 

### Stream Temperature Database
- summary of existing usage (which agencies/users have uploaded data already, who has shown interest)
- review of major user requests (which to implement, which to hold off on?)
- plans for v0.2 release (batch upload, improved maps, bug fixes)
- quality control of temperature data (what are some automated checks, how can we use the model predictions to flag suspicious datasets)
- how to handle different measurement frequencies and compute daily means
- NorEaST linkage (jeff will explain the initial retrieval from noreast, how much effort to spend linking noreast to sheds, or vice versa?)

### Input variable and output database(s)
- what's in the database now, what needs to get added?
- how will we update new input variable data?
- how will model output be updated and stored?
- how will model output be linked to graphs

### Expert model database
- what will this look like and how will it be linked?

### Stream Temperature Model
- brief description on the model (how it works, what it can be used for)
- status of running it via SHEDS

### Stream Flow Model (Ana)
- brief description of the model
- next steps to integrate with SHEDS
    - incorporating climate data (and flow data?) into SHEDS database 
    - modifying scripts to use new data structure and run via SHEDS
- who are the users for this?
- what outputs/products to make available from SHEDS?
    - i.e. time-series for single site, averages for numerous sites, flood exceedance probabilities from AMS, etc 
- support for simulated/future climate scenarios?
    - do users need to provide these time-series, or does SHEDS provide GCMs, weather generator output, etc

### Fish Data/Models (Jason/Ben)
- status and plans (what do we have now, how will we store fish data, how do the models work, what kind(s) of interfaces do we need)

### Expert models 
- status and plans

### Decision Support Applications

- culvert prioritization
- stream temperature model (what decisions to support exactly?)
- others? 
- RAK added (?): Scenario planning for a subset of outputs and management levers/actions (motivated by workshops)

## Day 2 (Feb 13): Stream Temperature Model

- overview of how the model works, what we can do with it (nested structure, derived metrics, daily predictions, etc)
- review model scripts for calibration and prediction (demonstration/requirements of job queue workflow)
- define data structures for storing model parameters/output in database
- design user interface (maps of derived metrics, prediction timeseries)
    - taxonomy of visualization (matt)
    - [9-Step Design Process](https://docs.google.com/document/d/1dHAEgedTqRKZFIjYb9azYXa9UyNbB3vQsPJGkNaDOog/edit?usp=sharing)