# Astroplanning use cases

## Jazmin BM

## Christoph D

## Eric J

## Brett M

## Adrian P-W

## Erik T: Single-object/long-slit spectroscopy

### Inputs
* A list of targets that need to be observed one at a time.  
* A particular sky PA, different for each target.
* A particular exposure time (might be different for each target) - can be interpreted as a *minimum* time, allowing for longer observations if it makes sense.
* Minimum useful observable airmass
* Observatory parameters (minimum altitude, location, time, etc.)
* A particular date (or multiple dates) for the observing run.

### Outputs/Optimizations
* Order and time of observation for each target.
* Should be at the lowest airmass possible. 
* Bonus for getting them to be observed such that their sky PA is as close as possible to the parallactic angle.  
* Extra bonus points if slew time from target-to-target is minimized.
* Ideally, could be re-calculated on the fly during the night to adapt for changing conditions.