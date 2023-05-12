Ties to [issue #59](https://github.com/ironwoodcall/TagTracker/issues/59)

# Proposed (draft) Style Guide for Colours

## Implementation
If we come up with names of styles (prompt, title, normal, highlighted, tag, ....) then we can make a bunch of tiny helper functions to supply the codes.  This makes it easy to adjust a style.  E.g.
```
    def title_style (text:str) -> str:
        return f"{colorama.Fore.CYAN}{colorama.Back.BLACK}{text}{colorama.Style.RESET_ALL}"
```

The most important thing seems to be the naming of the styles and when/where they're used.

|Style name|Used for|Possible colours|
|---|---|---|
|TITLE|titles of reports; one- or two-line (ok) responses|white on blue|
|PROMPT|prompts from the system to the user|green on black|
|HIGHLIGHT|table headers|bright cyan on black|
|WARN|something a bit wrong (e.g. bad input, not a tag...)|bright red on black|
|ERROR|something very wrong...?|black on red?|
