# \[zsy.cycle~\]

```
┌────────────────────────────────────────────────────────────────────────────┐
│ ┌──────────────────────────────────────────────────────────┐               │
│ │[zsy.cycle~]                                              │               │
│ │                                                          │               │
│ │A sine wave generator that works like the stock [cycle~]  │               │
│ │object, but you can set the phase of the sine wave by     │               │
│ │sending a float (ranging from -1.0 to 1.0) to the right   │               │
│ │inlet.                                                    │               │
│ └──────────────────────────────────────────────────────────┘               │
│                                                                            │
│                                                                            │
│                                                                            │
│  (signal or float) set the                                                 │
│  frequency of sine wave                                                    │
│              ║  ┌─────┐                                                    │
│   ╔══════════╝  │     │                                                    │
│   ▼             ▼     │                                                    │
│  ┌─┐           ┌─┐    │     (float) set the phase                          │
│ ┌┴─┴───────────┴─┴┐   │     of sine wave                                   │
│ │zsy.cycle~       │   │               │                                    │
│ └┬─┬──────────────┘   │               │                                    │
│  └─┘                  └───────────────┘                                    │
│   ║                                                                        │
│   ║                                                                        │
│   ║                                                                        │
│   ╚════════════╗                                                           │
│                ║                                                           │
│                ║                                                           │
│                ▼                                                           │
│   (signal) sine wave output                                                │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```