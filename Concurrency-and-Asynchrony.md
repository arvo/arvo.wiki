Concurrent and asynchronous execution in Arvo.

1. Processes
2. Waiting for Processes
3. Specification of the Process Graph

# Processes

Processes in Arvo are quite different from those in other programming languages. Similar to other languages, Arvo processes contain a local state and expression that can be executed concurrently with other processes. However, they are differebt because they can be compressed into a single sequential process, bound to a single underlying thread, or shared across multiple underlying threads. 

It is best to think of Arvo processes as _virtual_ processes; a local state and expression that is free to execute concurrently with other _virtual_ processes, but it is also free to execute sequentially (although, there are certain rules about when this can, and cannot, happen). Because we cannot know how an Arvo process will be executed, it is always necessary to think of them as concurrent, even if they might be executed sequentially.