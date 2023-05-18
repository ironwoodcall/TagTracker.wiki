
```
[gsheet --> csvc2tracker --> tt_datafile -->]

  tagtracker
    |
    +---> csv extracts---------------------------------------------------------------------+
tt -+---> visits information----------------------------------------------+                |
    +---> day-end summary information --------+                           |                |
                                              |                           |                |
                                              |                           |                |
                                              V                           V                |
manual day-end info (e.g. registrations) --> google day-end form----???-->|                |
                                                                          |                |
                                                                          V                |
                                                                    visits db on Drive     |
                                                                          |                |
                                                                    make csv extracts      |
                                                                          |                |
                                                                          V                V
                                                                     various csv extracts on Drive
                                                                     (or static html if required?)

```