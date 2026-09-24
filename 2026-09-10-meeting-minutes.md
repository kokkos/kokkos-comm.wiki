Attendance: Carl, Matt, Nicole, Cedric, Stephen, Gabriel, Hugo

No meeting 10/8

PRs that need attention:
- 272
- 273
- 268 (probably merge)
- 231

Nicole / Evan / Stream Triggering
- benefits hard to find in small test cases, expect larger examples to show more
    - #231 
        - Plain MPI version
        - Kokkos Comm core API version
    - #230 Stream Triggering variant of Heat3D
- stream triggering performance worse than MPI version. May be on the stream triggering / libfabric side.

Carl / proxy app porting
- resume working on miniFE

Carl / Kaelyn + RAMC
- Carl: RAMC + Kokkos Comm, maybe Kaelyn can be a good partner for that.

Remi / Kokkos Comm error handling
- #273 Some things can be caught at compile time, no problem
- #272 Traditionally we abort, but as a library that may not be the ideal behavior.
    - Are we stricter than MPI and NCCL? Is that desirable?
    - e.g. if we fail to allocate an optional temporary buffer that we only use to speed things up, should we fail or degrade silently?
    - What do we do with things that are more properly "warnings", could always just print once.

CEA / RCCL interest / RCCL backend from U. Delaware

- Upcoming AMD-based systems at CEA
    - Remi "AdAstra" (French mini- Frontier), Remi reports this works.
    - Carl "El Dorado" (SNL mini- El Cap)

EuroMPI
- Schedule available, Can we get a preprint of the EuroMPI paper?
- Nicole, Gabriel, Hugo
- Matthew Dosanjh and Gabriel at the MPI forum

Gabriel
- Power iteration with Kokkos Comm and Kokkos Kernels. Achieved communication/computation overlap, performance limited by GEMV
- Working on Ph.D thesis
    - Lulesh, probably need an abstraction over groups in NCCL/RCCL, not clear how to couple that with MPI, Carl did a bit of exploring in #100
