```
┌──────────────────────────────────────────────────────────────────────┐
│┌────────────────────────────────────────────────────────────────────┐│
││[zsy.dict.defval] is a [dict] compatible object. It provides a way  ││
││to get the default value of a key if the key is not present in the  ││
││dictionary                                                          ││
││                                                                    ││
││[zsy.dict.defval] require the name argument. So you always use it as││
││[zsy.dict.defval dictname]. It adds 2 command messages: defset and  ││
││defget.                                                             ││
│└────────────────────────────────────────────────────────────────────┘│
│                                                                      │
│ Two more messages besides the normal [dict] messages:                │
│                                                                      │
│ (defget key defvalue): if key exists in dictionary, the              │
│ corresponding value will be sent out; else the defvalue will         │
│ be sent out                                                          │
│                                                                      │
│ (defset key defvalue): if key exists in dictionary, the value        │
│ is untouched; else the value is updated with defvalue                │
│                                │                                     │
│                                │                                     │
│  ┌─────────────────────────────┘                                     │
│  │                                                                   │
│  ▼                                                                   │
│ ┌─┐                                       ┌─┐                        │
│┌┴─┴───────────────────────────────────────┴─┴┐                       │
││zsy.dict.defval dictname(required)           │                       │
│└┬─┬──────────┬─┬────────────┬─┬───────────┬─┬┘                       │
│ └─┘          └─┘            └─┘           └─┘                        │
│  │            │              │             │                         │
│  │            │              │             │                         │
│  │            │              │             │                         │
│  └────────────┴─────┬────────┴─────────────┘                         │
│                     │                                                │
│                     │                                                │
│                     │                                                │
│                     ▼                                                │
│       These outlets work like                                        │
│       [dict]'s outlets                                               │
│                                                                      │
│                                                                      │
│                                                                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```