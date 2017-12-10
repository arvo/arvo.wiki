Concurrent and asynchronous execution in Arvo.

# Parallel vs. Asynchronous vs. Concurrent

In the wild, there are many different definitions for these terms and they are often used, incorrectly, interchangeably. We provide our own definitions to remove ambiguity.

_Parallel_ events occur in exact simultaneity.

_Asynchronous_ events occur out of order but are not executed in parallel.

_Concurrent_ events happen in a non-deterministic order. It is the most general way to define order since the two events may ultimately occur in parallel, in sequence but out of order, or in strict sequence.

# Processes

Processes in Arvo are quite different from those in other programming languages. Similar to other languages, Arvo processes contain a local state and expression that can be executed concurrently with other processes. However, they are differebt because they can be compressed into a single sequential process, bound to a single underlying thread, or shared across multiple underlying threads. 

It is best to think of Arvo processes as _virtual_ processes; a local state and expression that might execute asynchronously, or in parallel, with other _virtual_ processes, but it might execute sequentially with other _virtual_ processes. It follows that all Arvo processes are concurrent, because we cannot predict their order of execution.

## Definition

## Waiting on a Process

## Lifetimes