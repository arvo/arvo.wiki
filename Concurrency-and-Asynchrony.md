Concurrent and asynchronous execution in Arvo.

1. Processes
2. Waiting for Processes
3. Specification of the Process Graph

# Processes

A process in Arvo is quite different from other programming languages. Similar to other languages, Arvo processes are a local state and behaviour that can be executed concurrently with other processes. However, they differ in that they can be compressed into a single sequential process, bound to a single underlying thread, or shared across multiple threads.