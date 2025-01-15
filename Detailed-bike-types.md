These relate to extending TagTracker to keep track of what type of bikes are coming in.  Discussion in Issue #461 (https://github.com/ironwoodcall/TagTracker/issues/461)

Bikes would have a location (Racked or On-floor [as R and O are already used for this]) which is simply what kind of tag it has been given.
They would also have a type code for detail about what type of ike it is.  Optionally (for efficiency &/or during training) there could
be a default type, based on the location.  (See issue link above for more thorough discussio.)


For efficiency, codes should be single-letter and mnemonic.  The code list would be posted and would be available in online help.

| Code | Bike Type                                      | Mnemonic/Notes       |
|------|-----------------------------------------------|----------------------|
|   E  | Electric regular bikes                        | E(lectric)           |
|   B  | Electric cargo bike - Bucket style            | B(ucket)             |
|   L  | Electric cargo bike - Longtail                | L(ongtail)           |
|   A  | Recumbent bikes or any types of adaptive bikes| A(daptive) or A(ngled-back)      |
|   S  | Electric scooters                             | S(cooter)            |
|   P  | Human-powered conventional bike               | P(edal-powered) -- this is the default for 'Racked' location      |
|   C  | Human-powered cargo bike (of any style)       | C(argo)  *this one might get accidentally used a lot for an electric cargo bike. Consider another letter*            |
|   R  | Unspecified/other racked                      | R retained for back-compatibility.                       |
|   O  | Unspecified/other on-floor                    | O retained for back-compatibility. This is the default for 'On-floor' location     |


***
Old Stuff - ignore below this line.

- R = regular/manual
- O = unspecified/other oversize
- E = normal e-bike
- C = cargo bike
- T = bike with Trailer
- S = scooter
- U = unusual - eg stroller, mobility scooter, skateboard, etc (or this could be folded into 'O')


Suggested bike types:

Electric regular bikes 
Electric cargo bike- front loader vs longtail 
Regular cargo bike (not electric) 
Recumbent bikes or any types of adaptive bikes 
Electric scooters 

Additional:

unspecified/other racked
unspecified/other on-floor

