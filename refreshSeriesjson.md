# [API] refreshSeriesjson

**action**:  refresh / create the series.json files.

**restrictions**: argument provided will restrict the data-set.

**arguments allowed** _(only one may be chosen)_:
- will accept values in a _list_ format, or a specific _comicid_
- will also accept specific value of:
    - ```missing```-> will perform _action_ on all series that do not currently have a series.json file.
    - ```all``` --> will perform _action_ on all series in the watchlist.
    - ```refresh-missing``` --> as per the ```missing``` value, but will refresh each series in order to make sure data is current.