Attendance: Carl, Stephen, Cedric, Evan, Nicole, Gabriel, Tim Niklas Uhl (MPI languages working group), Matthew

Welcome to Tim
- Chatted with Gabriel at EuroMPI, just listening in
- Interest / working on C++ interface for MPI

EuroMPI
- [Tim's slides from EuroMPI](https://eurompi.org/assets/slides/EuroMPI-2026-10-07-Uhl_Concepts%20in%20Practice:%20C++%20MPI%20Bindings%20for%20the%20HPC%20Ecosystem.%20From%20a%20Standardizable%20Core%20to%20a%20Composable%20Interface.pdf)
- [repo for KaMPIng v2](https://github.com/kamping-site/kamping-v2)
- Gabriel's talk: differences in execution models between MPI/xCCL and how to get them into a single API.
    - Gabriel will present to MPI language working group at some point in the future
- Nicole's poster
- [MPI Language Meeting](https://kit-lecture.zoom-x.de/j/64625921135?pwd=YbLiIytHRmasLAbApbI379QnGQET3y.1)

Nicole / Evan / Stream Triggering
- coming to ABQ week of 10/26
- performance for large messages looks good (>= 512KB)
    - Consult with Patrick / Derek
    - Try to talk with Whit next week

Carl / proxy app porting
- miniFE port in progress

Carl / Kaelyn + RAMC
- Carl: RAMC + Kokkos Comm, maybe Kaelyn can be a good partner for that.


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
- Gabriel copy/search-replace the NCCL backend -> RCCL
    - Remi "AdAstra" (French mini- Frontier)
    - Carl "El Dorado" (SNL mini- El Cap)

Gabriel working on Ph.D thesis

Cedric
- CEA intern porting a mini-app used for summer school
    - Kokkos + MPI / Kokkos + NCCL / Kokkos + Kokkos Comm (we can compare!)
- pushing on spack for Kokkos Comm
    - will need to update the recipe for RCCL
    - https://github.com/spack/spack-packages/pull/5078

Stephen
- parallel std::exec at Liege and SNL, Stephen trying to get everyone talking

