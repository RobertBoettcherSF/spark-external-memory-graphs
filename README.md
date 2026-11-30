# spark-external-memory-graphs

Ada SPARK implementation of an I/O block manager for external memory graph algorithms, based on Alka's 2010 thesis 'Efficient Algorithms and Data Structures for Massive Data Sets'. Formally verified to ensure memory safety and absence of runtime errors during bounded edge streaming and block processing.

## What is in it

`External_Memory_Graphs` (`external_memory_graphs.ads`, `.adb`, version 0.01) models the block of the External Memory Model:

- `Max_Edges_Per_Block` (4096) is the block size B.
- `Edge` is an undirected weighted edge (`U`, `V`, `Weight`) for a Minimum Spanning Tree algorithm.
- `IO_Block` is one block of edges moved between secondary and main memory, with a `Count`.
- `Initialize_Block` empties a block (`Post => Block.Count = 0`).
- `Append_Edge` adds an edge when there is room and reports `Success`; the postcondition states that the count grows by exactly one on success and is unchanged otherwise.

## Build

```sh
gprbuild -P massive_data_sets.gpr
```

It is a library project with no main program. The `Prove` package in `massive_data_sets.gpr` sets the GNATprove switches.

## License

See `LICENSE`.
