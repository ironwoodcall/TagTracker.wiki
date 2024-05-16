Version 2 is intended to make tagtracker more usable by bike parking services that are not set up the same way as Victoria's.

- allow much more flexible tag labels (issue #427)
- allow re-use of tags (ie track visits, not tags) (issue #394)
- reduce device dependency (could it work in a py environment on an ipad?)
- improve ease of installation and configuration


Random implementation notes
### BikeTag - the use of a tag
```
Attributes
- tagid
- status [IN/IN_USE, USED/DONE/RETURNED/OUT, NEW/UNUSED, RETIRED]
- visits[BikeVisit]
Lower-level methods
- start_visit( time )
- finish_visit( time )
- latest_visit() -> BikeVisit
Higher-level Methods
- check_in( time)
  - edit_in( time )
- check_out( time )
  - self.status == IN
    - self.finish_visit( time )
- edit_in( time) <-- are these the same as check_in & check_out? Or vice versa?
  - self.status == UNUSED
    - self.start_visit(time)
  - self.status == IN and self.status == OUT len(self.visits) == 1
    - self.latest_visit.time_in = time
  - otherwise ERROR
- edit_out( time )
  - self.status must == IN
 
- delete_in
- delete_out
```



### BikeVisit -- a visit of a bike
```
- seq# [immutable]
- time_in:VTime
- time_out:VTime or ""/None
- tagid:TagID
```

Trackerday obj
- list/dict of visits

- create list of BikeTags from list of BikeVisits
- create list of BikeVisits from list of BikeTags

## Freeform tags

- what is a valid tag?
- anything that's in config

- fold all tags uc and compress out lead 0s in numeric sequences

## Commands and messages
- remove option to delete "both"