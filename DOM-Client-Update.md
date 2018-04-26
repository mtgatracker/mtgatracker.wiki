# Major logging differences

**Event.JoinQueue**

Used to show:
```
  "params": {
    "queueId": "ConstructedRanked1",
    "deckId": "59d2277a-a04f-4353-83be-0f567b396640"
  },
```

Now shows:
```
  "params": {
    "queueId": "ConstructedRanked1"
  },
```

Consider (from new log, immediately before queueing):
```
4/26/2018 1:35:17 PM Response 43: Event.DeckSubmit {
  "Id": "1d633e2d-558e-44e6-9cfa-7e6121578b63",
  "InternalEventName": "ConstructedRanked1",
  "PlayerId": "6A250A78F6933705",
  "ModuleInstanceData": {
    "DeckSelected": true
  },
  "CurrentEventState": "ReadyToMatch",
...
```