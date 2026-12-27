- The client entry is derived from the node's call at serialization time: the node is a client entry if a child call has it as client entry point.
     No new node bit is needed, as child calls are attached and sent before their parent call.
-
- **A client entry node bit in the CE.** Rejected: it must be set at every place assigning a client entry point and stays stale after a web request and web service merge.