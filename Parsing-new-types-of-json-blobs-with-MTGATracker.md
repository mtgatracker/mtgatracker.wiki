If there's a json blob that you know appears in the log, but that MTGATracker doesn't yet do anything with / know how to handle, it's probably pretty easy to get MTGATracker to start recognizing it. You only need to make two modifications:

1. Create a "parser" function that accepts a dict (the json blob) in `parsers.py`. Do your custom logic on that data here.
2. Modify a "dispatcher" that conditionally routes a json blob to your parser function in `dispatchers.py` . **Note**: if the blob you are interested in is not super descriptive, but there is a "title" in the metadata around the json blob, the title of the block may already be patched in. Consider the raw log of `PlayerInventory.GetPlayerCardsV3` for example:

```
4/10/2018 10:22:34 AM Response 100: PlayerInventory.GetPlayerCardsV3 {
  "65049": 1,
  "64817": 1,
  "65779": 1,
  "65489": 1,
  "65835": 1,
  "66687": 3,
  "66163": 1,
  "66063": 1,
  # ...
}
```

In this case, the title `PlayerInventory.GetPlayerCardsV3` is inserted into the dict passed to the dispatcher as `block_title`:

```
json_block = {
  "block_title": "PlayerInventory.GetPlayerCardsV3",
  "65049": 1,
  "64817": 1,
  "65779": 1,
  "65489": 1,
  "65835": 1,
  "66687": 3,
  "66163": 1,
  "66063": 1,
  # ...
}
```

Therefore, the dispatcher can check if 1) block title exists, and 2) if so, if it matches, e.g.:

```
    elif "block_title" in blob and blob["block_title"] == "PlayerInventory.GetPlayerCardsV3":
        parsers.parse_inventory(blob)
```

The rest of the magic of pulling JSON out of the messy `output_log.txt` file is already handled for you elsewhere. You probably don't need to worry about it.

There's a full example of implementing a new dispatcher and parser skeleton for GetPlayerCardsV3 here: https://github.com/mtgatracker/mtgatracker/commit/6804351236d4c58af4173ff05f07add83f2b9489 .