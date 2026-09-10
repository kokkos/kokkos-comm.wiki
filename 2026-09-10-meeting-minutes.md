Attendance: Carl, Evan, Stephen, Remi Bourgeois, Nicole, Matt, Gabriel, Hugo

Nicole / Evan / Stream Triggering
- stream triggering backend prototype working. Derek re: performance, seems okay
- benefits hard to find in small test cases, expect larger examples to show more
    - Kokkos Comm Heat3D and Stream Triggering variant of Heat3D

Carl / proxy app porting
- resume working on miniFE

Carl / Kaelyn + RAMC
- Carl: RAMC + Kokkos Comm, maybe Kaelyn can be a good partner for that.

Gabriel working on Ph.D thesis
- port of Lulesh, started with existing Kokkos port

Remi / Kokkos Comm error handling
- error type
    - internal error or backend error
- return std::expected rather than request
- what to do with distributed errors (one rank has an error)
- bounds checks in API calls (e.g. allreduce send/recv same size) -> distributed error problem
    - can we also handle this in a distributed way?
    - levels of runtime safety that can be enabled / disabled

CEA / RCCL interest / RCCL backend from U. Delaware
- Upcoming AMD-based systems at CEA
- Gabriel copy/search-replace the NCCL backend -> RCCL. Untested.
    - Remi "AdAstra" (French mini- Frontier)
    - Carl "El Dorado" (SNL mini- El Cap)
- Cedric: RCCL can have different behavior; past experience suggests it's not quite 1-to-1; separate backend is justified for now.
    - "XCCL" maybe in the future? Probably worth a web search 

EuroMPI
- Schedule available, Can we get a preprint of the EuroMPI paper?
- Nicole, Gabriel, Hugo
- Matthew Dosanjh and Gabriel at the MPI forum

Cedric / ADAC (CEA/DOE meeting / conference thing in Cologne)
- present CEA work on Kokkos and Kokkos Comm

Gabriel
- MPI Persistence PR, nice improvements
- Collective benchmarks: substantial overhead for small data sizes vs. NCCL
    - overhead may be creation of events so we can wait.

