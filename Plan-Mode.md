# Plan Mode
This can be used to scan large areas for spawnpoint data. First you need to create plans, there are 4 different formats for this, 'seikur0_s2', 'seikur0_spir', 'seikur0_circle' and 'raw'. Now you may already wonder, why I named these formats after myself. The reason is simple, with this planning upgrade I meant to create a standard for large scale spawn point scanning. For this I created a very efficient grid covering the earth with circles in a very efficient way, so these three formats use this grid and thus it's very specific. Now the different plan formats, they're all json and the filename doesn't matter:

### seikur0_s2:

    {
     "type": "seikur0_s2",
     "token": "47b729"
    }

It has the type, the token as google s2 cell token (this one is level 10). So it'll scan all grid points within that s2 cell.

### seikur0_spir:

    {
     "type": "seikur0_spir",
     "location": [53.0,8.0],
     "range": 30
    }

It has the type, the location as latitude/longitude in degrees and the range in hex layers.

### seikur0_circle:

    {
     "type": "seikur0_circle",
     "location": [53.0,8.0],
     "radius": 30
    }

It has the type, the location as latitude/longitude in degrees and the radius in meters.

### raw:

    {
     "type": "raw",
     "id": "something_unique",
     "locations": [[53.0,8.0],[53.1,8.1],[53.2,8.2]]
    }

It has the type, the id (used to have a unique filename of the learning file) and the scan locations, that you'll actually scan.

### subplans:

For all these types the two entries subplans and subplan_index can be added to mark the plan as being split into multiple parts, example:

    {
     "type": "seikur0_spir",
     "location": [53.0,8.0],
     "range": 30,
     "subplans": 2,
     "subplan_index": 1
    }

with the example being part 1 of 2. By using that you can divide it up into different runs to fit your needs or your number of workers.

## Automated Plan Creation
So for now I included a tool, spawnview.py, which can be used to click level 10 s2 cells in a map to select your planned scan area. Then at the end you can right-click and save the plans. You'll also be able to select into how many parts you want to split each level 10 cell.

1 part needs ~160 workers, which is above the softban limit for most people.

2 parts need ~80 workers and so on

Now the plans will be saved in the res/learning/learn_plans/new folder. To use the plans with the id0 profile put them from that folder into the id0 folder, same with other ids. Then start that id normally, but use the '-p' Parameter. It'll start working through all these plans at a rate of ~one plan/hour, slightly more.

## Quality of the scan files

From now on the learning files will also include some parameters about the scan, with the goal of knowing instantly if it went as it should.

empty: Tells you how many areas were empty for each run, if it suddenly increases by a lot, this can indicate softban issues.

emptynum: Tells you how many areas were empty during all runs, shouldn't be too far away from the empty values.

totalnum: How many areas were scanned as part of this file

workers: How many workers were used

retries: Tells you how many retries were used for each run, a cell which first comes up as empty and after a rescan not anymore is a retry (false negative). Some of these are normal.

compromised: Tells you if the time distance between two scans for an area was above 15 minutes at any point, leaving the scan unable to safely detect the spawn point type.

undefined: Tells you how many undefined/-1 type spawn points you got at one glance.

runtimes: Tells you the times each run needed. Should be below ~12 minutes.

## Help wanted

If you complete seikur0_s2 type plans or if you have any learning files created with my tool in general, I'd like to have them, so I can collect them and create a larger database. So if possible I'd like you to send me these files per mail: seikur00@gmail.com I'll share them somewhere, maybe Google Drive, so everyone can access them. Thanks :)