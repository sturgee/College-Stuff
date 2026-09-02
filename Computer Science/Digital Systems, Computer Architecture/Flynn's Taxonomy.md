Flynn's Taxonomy is a classification of computer architectures that group different designs of processors, memory, etc that make a computer.

Four classes of architecture were initially (1966, later three more were added in the revision in 1972) proposed. These are SISD, SIMD, MISD and MIMD.

Abbreviations: **I**nstruction, **D**ata, **S**ingle, **M**ultiple

## SISD (Single instruction stream, single data stream)
A sequential computer with a single Control Unit (CU) fetches a single instruction stream (IS) from the memory and produces the appropriate control signal to direct the processing element (PE) on a single data stream (DS).

## SIMD (Single instruction stream, multiple data stream)
A single instruction is simultaneously executed on multiple different data streams. The instructions can be executed sequentially (by pipelining) or in parallel.

## MISD (Multiple instruction stream, single data stream)
Multiple instructions operate on a single data stream. Very uncommon architecture. A use case would be heterogeneous systems that need to agree on a single answer.
## MIMD (Multiple instruction stream, multiple data stream)
Multiple independent processors execute different instructions on different data streams. Most common architecture in modern computers.