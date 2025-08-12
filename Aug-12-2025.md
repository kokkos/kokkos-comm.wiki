Attds: Stephen, Gabriel, Cedric, Hugo, Evan, Kaelyn, Vivek, Nicole

## Carried forward from last time

* Today we are still on Teams, but hope to move to HPSF Zoom soon
  * Cedric will follow up

## General Topics

* Nicole: persistent API
  * Merged
  * Another student may follow up on this

* Nicole & Evan: Stream triggering in Kokkos Comm
  * Matthew: consider not providing a "wait" thing, rather just "test"
  * Evan: currently provide an enqueued wait
    * In traditional MPI, this would just be fence() + wait

* Carl: Kokkos Comm as Trilinos package PR
  * Feedback from the Trilinos framework experts, haven't digested it yet
  * Current approach works and Nicole is using it

* CEA has revived the NCCL work, with PR ready for Carl to review.
  * Compile-only test on GitHub actions
  * Few revisions suggested by Cedric
  * Mostly ready to go

## Round Table

