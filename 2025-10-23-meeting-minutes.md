**Attendees:** Carl, Matthew, Kaelyn, Stephen, Gabriel, Patrick, Evan

**NEXT TIME ON ZOOM**

## Carried forward from last time

* Today we are still on Teams, but hope to move to HPSF Zoom soon
  * Mailing list
  * Linux Foundation account to see recordings, etc
    * probably can join without an account
  * Cedric will try to get everyone invited
  * Kokkos project calendar: https://zoom-lfx.platform.linuxfoundation.org/meetings/kokkos-project?view=week

## General Topics

* NCCL CI (Gabriel)
  * UBI9 Image (kind of like RHEL)
    * Carl will add NCCL to the UBI9 image as a first try
  * Carl will merge NCCL PR, and then Gabriel will do follow-up to run tests

* Meeting Time
  * Gabriel will check with CEA, if they are free, move series to Thursdays at same time
  * Try for Zoom next time
  * https://zoom-lfx.platform.linuxfoundation.org/meetings/kokkos-project?view=week
    * Navigate to the next Kokkos Comm meeting time
    * Click on the event
    * See the zoom info

## Round Table

* Nicole
  * Working to figure out what RMA stuff to work on with Kaelyn
  * Schedule meeting with Carl & Stephen to go over Tpetra problems
  * Working on a paper with Evan

* Patrick
  * Stream Triggering interface in MPI
  * Functional implementation with persistent sends/recvs on Tioga (MI250X) and Tuolumne (MI300A)
  * How could this be integrated into Kokkos Comm
    * Stream-Triggered persistent Send/Recv
  * Foresee (/ already experienced) problems with sharing NIC resources between multiple processes and/or communication backends

* Gabriel
  * Presenting Kokkos Comm to internal CEA workshop in 2wks
  * Paper on NCCL backend / benchmarks / analysis
  * Improving CMake