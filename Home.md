# Architecture 

## Flight System

### Single producer, multi-consumer model

Producer is responsible for polling flight instrumentation sensors, moving those values into memory locations shared between itself and the consumers (one memloc per consumer), and notifying each consumer that new data is available.

