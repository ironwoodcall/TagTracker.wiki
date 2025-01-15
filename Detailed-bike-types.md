These relate to extending TagTracker to keep track of what type of bikes are coming in.  Discussion in Issue #461 (https://github.com/ironwoodcall/TagTracker/issues/461)

Bikes would have a location (Racked or On-floor [as R and O are already used for this]) which is simply what kind of tag it has been given.
They would also have a type code for detail about what type of ike it is.  Optionally (for efficiency &/or during training) there could
be a default type, based on the location.  (See issue link above for more thorough discussio.)


For efficiency, codes should be single-letter and mnemonic.  The code list would be posted and would be available in online help.

| Code | Bike Type                                      | Mnemonic/Notes       |
|------|-----------------------------------------------|----------------------|
|   E  | E-bikes with conventional geometry                        | E(lectric)           |
|   B  | Bucket-style e-cargo bikes            | B(ucket)             |
|   L  | Longtail-style e-cargo bikes          | L(ongtail)           |
|   A  | Recumbent bikes or any types of adaptive bikes| A(daptive) or A(ngled-back)   Uncommon so likely to be miscategorized.   |
|   S  | Electric scooters                             | S(cooter)            |
|   C  | Human-powered cargo bike (of any style)       | C(argo)  *this one might get accidentally used a lot for an electric cargo bike. Consider another letter*          Uncommon so likely to be miscategorized.  |
|   R  | Regular (pedal-powered) bike                  | R was the code for 'regular' in previous system               |
|   O  | Unspecified/other on-floor                    | O retained for back-compatibility. This is the default for 'On-floor' location.     |

Considerations:

- The more categories, the more likely bikes will be misclassified, particularly for less common types.  If there is a less-numerous category of special interest (e.g. adaptive?) then its numbers will be of low quality.
- Additional categories?
  - T for bike with trailer?
  - M for monstrous (e) bikes?
  - O would presumably also include perambulators, hoverboards, tandem bikes, mobility scooters.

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

