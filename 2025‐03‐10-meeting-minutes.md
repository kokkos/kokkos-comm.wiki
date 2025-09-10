* Evan: HPSF Conference Proposal
  * 20 min presentation on Kokkos Comm for KUG
  * HPSF will announce agenda tomorrow
* Nicole: Persistence API
  * Draft PR will be coming up shortly, feedback is appreciated
    * https://github.com/kokkos/kokkos-comm/pull/156
  * Vision: start with an interface that can be backed by MPI one-sided and persistent
* Carl: GPU CI @ Sandia
* Vivek
  * Collective aggregation of autotuning parameters
  * currently happens within Kokkos tools callbacks
    * thinking about what happens if different procs have different tools callbacks
* Matthew:
  * MiniMod - proxy app for exploring communication patterns
    * might unlock lots of easy testing, not clear if there is a good connection to autotuning