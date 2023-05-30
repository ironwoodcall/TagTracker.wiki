**DONE**, Monday 2023-05-29

- add `$HOME/TagTracker` on `PATH`, in `.bash_profile`
- add startup message to `.bash_profile`, something like
  - `echo to run TagTracker enter 'startup'`
- test startup script & that it repeats
- (try `import readline`)
- pull new version --> this was messy.
- combine different *.cfg files into `tags.txt`.  Here are the header values:
```
# Tags configuration file for TagTracker

# Regular bike tags are tags that are used for bikes that are stored on racks.
# List tags in any order, with one or more tags per line,
# separated by spaces or commas.
# E.g. bf1 bf2 bf3 bf4
Regular-bike tags:

# Oversize bike tags are tags that are used for oversize bikes.
# List tags in any order, with one or more tags per line,
# separated by spaces or commas.
# E.g. bf1 bf2 bf3 bf4
Oversize-bike tags:

# Retired tags are tags that are no longer available for use.
Retired tags:

# Colour codes are used to format reports.
# Each line is one- or two-letter colour code then the name of the colour
# E.g. r red
Colour codes:

```