# 5-Stage-Pipelined-Processor-Cache-Memory-AXI

This repository contains the implementation of a 5-stage pipelined processor integrated with a set-associative cache memory and AXI-Lite master interface. The design takes care of pipeline hazards using forwarding and stalls.

Features
5-Stage Pipeline: The processor is divided into five stages:
Instruction Fetch (IF)
Instruction Decode (ID)
Execute (EX)
Memory Access (MEM)
Write Back (WB)
Set-Associative Cache: The processor is equipped with a set-associative cache to speed up memory access. This cache improves the performance by reducing latency for frequently accessed data.
AXI-Lite Master Interface: The processor supports communication with external peripherals or memory systems through an AXI-Lite master interface.
Hazard Handling: Hazards are handled effectively through:
Forwarding: Data forwarding is used to eliminate read-after-write hazards, allowing for smoother pipeline execution.
Stalls: Pipeline stalls are used when necessary to handle control hazards and data hazards that cannot be resolved by forwarding.

Design Overview
1. 5-Stage Pipeline

The processor is designed with a classic 5-stage pipeline:

IF (Instruction Fetch): Fetches instructions from memory.
ID (Instruction Decode): Decodes the fetched instruction and reads the register values.
EX (Execute): Performs arithmetic or logic operations.
MEM (Memory Access): Accesses data memory if needed.
WB (Write Back): Writes the result back to the register file.
2. Set-Associative Cache

The processor includes a set-associative cache that improves memory access times. It uses a simple direct-mapped cache with configurable associativity. Cache hits result in immediate data retrieval, while cache misses trigger memory access.

3. AXI-Lite Master Interface

The processor supports the AXI-Lite protocol to communicate with external memory or peripherals. This allows for efficient memory-mapped I/O operations.

4. Hazard Management

To manage hazards in the pipeline, the design uses:

Data Forwarding: Forwarding paths are set up to forward data between pipeline stages without having to wait for write-back, reducing stalls.
Stalls: Pipeline stalls are inserted to handle control hazards (branch instructions) and situations where data forwarding cannot resolve a hazard.
