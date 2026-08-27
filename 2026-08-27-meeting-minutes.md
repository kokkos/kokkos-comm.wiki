Nicole / Evan / Stream Triggering
- Evan adapting Heat3D for Kokkos comm stream triggering
    - Some additional API calls that are not covered by Kokkos Comm. Design discussion about where MPI fits in related to Kokkos Comm.
    - We don't want the "normal" users to encounter MPI advance.
- Nicole porting Heat3D to newer Kokkos Comm

EuroMPI
- Nicole, Gabriel, Hugo
- Matthew Dosanjh and Gabriel at the MPI forum

Carl / proxy app porting
- resume working on miniFE

Kaelyn + RAMC
- Carl: RAMC + Kokkos Comm, maybe Kaelyn can be a good partner for that.

Evan will share stream-triggering slides

Cedric / ADAC (CEA/DOE meeting / conference thing in Cologne)
- present CEA work on Kokkos and Kokkos Comm

Gabriel working on Ph.D thesis
- port of Lulesh, started with existing Kokkos port

## From Last Time

Discussed MPI RMA prototype, see PR [#267](https://github.com/kokkos/kokkos-comm/pull/267) (Kaelyn, Nicole)

    Mentioned planned experimentation with RAMC

Presentation on stream-triggered extension of MPI persistence interface (Evan)

    Building on MPI Advance Stream Triggering, current work focused on CXI backend
    Reference Paper: [Co-Design and Evaluation of a CPU-Free MPI GPU Communication Abstraction and Implementation](https://arxiv.org/pdf/2602.15356) by Bridges et al.
    Running on Tuolumne, relevant branch [here](https://github.com/EvanDrakeSuggs/kokkos-comm/tree/stream-triggering)
    Currently blocking on non-contiguous case, because of wait on request to unpack the buffer. Investigating solution (Evan)
    Codevelopment within Kokkos Comm and [Cabana](https://github.com/ECP-copa/Cabana)
    Can the same thing be done with BXI? More research required.
        Could work, and also with Cornelis, unsure if hardware supported or software supported

Heat3D to be updated and added as a test to main repository, also test for stream-triggering (Nicole, Evan)
Trilinos/Tpetra development will continue, and provides experimentation opportunity for stream-triggering (Nicole, Evan)



