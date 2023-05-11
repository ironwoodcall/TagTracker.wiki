Ties to issue #59

# Proposed (draft) Style Guide for Colours

## Implementation
If we come up with names of styles (prompt, title, normal, highlighted, tag, ....) then we can make a bunch of tiny helper functions to supply the codes.  This makes it easy to adjust a style.  E.g.
```
    def title_tyle (text:str) -> str:
        return f"{colorama.Fore.CYAN}{colorama.Back.BLACK}{text}{colorama.Style.RESET_ALL}"
```
## Prompting the user
yellow on black

## Titles
cyan on black

## Normal line items
## Highlighted line items (e.g. "Total" at bottom of a list)

## Tags
Let's NOT try to mimic tag colours using screen colours.
1. fussy
2. uses up our entire colour palette
3. probably not enough colours in the palette

Tags could perhaps be black on white (so they sort of look like an object to themselves)?

## Errors and warnings
Errrors: yellow on red
Warnings: 


