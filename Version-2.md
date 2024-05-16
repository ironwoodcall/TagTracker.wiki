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
- bike_type [R,O]
Lower-level methods
- start_visit( time )
- finish_visit( time )
  - sets status, sets time_out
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
  - self.status == RETURNED
    - v = self.latest_visit()
    - v.time_in must be < time
    - v.time_out = time
  - self.status == IN
    - v = self.latest_visit()
    - v.time_in must be < time
    - self.finish_visit(time) 
- delete_in
  - self.status == IN
    - remove last element of visits list
  - else error
- delete_out
  - self.status == RETURNED
    - v = self.latest_visit()
    - v.status = IN
    - v.time_out = None
  - else error
```



### BikeVisit -- a visit of a bike
```
- seq# [immutable]
- time_in:VTime
- time_out:VTime or ""/None
- tagid:TagID

Methods
- __new__(tagid, time)
  - self.seq = ...seq..
  - self.tagid = tagid
  - self.time_in = time
- duration(default_time_out) -> int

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