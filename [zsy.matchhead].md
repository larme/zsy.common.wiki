```
╔════════════════════════════════════════════════════════════════════════════╗
║ /-----------------------------------------------------------------------\  ║
║ |[zsy.matchhead]                                                        |  ║
║ |                                                                       |  ║
║ |For a stream of integers, try to match the first several integers to a |  ║
║ |given list. If all these integers match the list, the rest items (no   |  ║
║ |need to be integers) will be sent out from the left outlet.            |  ║
║ |                                                                       |  ║
║ |There are two ways to specify the list to be match. Either use         |  ║
║ |[zsy.matchhead int1 int2 int3 …] format or send a (match int1 int2 int3|  ║
║ |…) message to the object’s right inlet.                                |  ║
║ |                                                                       |  ║
║ |Wether match or not, the status of object won’t change unless a (reset)|  ║
║ |message is sent to the object’s right inlet. Then the object will try  |  ║
║ |to match the first several integers in the coming streams to the given |  ║
║ |list                                                                   |  ║
║ \-----------------------------------------------------------------------/  ║
║                                                                            ║
║ single item stream input                                                   ║
║                                      commands in                           ║
║             │            ┌──────┐                                          ║
║    ┌────────┘            │      │    commands:                             ║
║    ▼                     ▼      │                                          ║
║   ┌─┐                   ┌─┐     │    (reset): rematch the incoming         ║
║  ┌┴─┴───────────────────┴─┴┐    │    message streams.                      ║
║  │zsy.matchhead 2 3 5      │    └────                                      ║
║  └┬─┬──────────────────────┘         (match list): Change the “head”       ║
║   └─┘                                (first n integer) to be matched. You  ║
║    │                                 need to send (reset) to make this     ║
║    │                                 object rematch the incoming message   ║
║    └──────────────────┐              streams according to the new “head”   ║
║                       │                                                    ║
║                       ▼                                                    ║
║                                                                            ║
║  Output the stream if the “head” is                                        ║
║  matched.                                                                  ║
║                                                                            ║
║  For example, if the input is 2, 3, 5, 7,                                  ║
║  11, …                                                                     ║
║                                                                            ║
║  Then for the above [zsy.matchhead] object,                                ║
║  it will output 7, 11, …                                                   ║
║                                                                            ║
║                                                                            ║
║                                                                            ║
║                                                                            ║
║                                                                            ║
║                                                                            ║
╚════════════════════════════════════════════════════════════════════════════╝
```