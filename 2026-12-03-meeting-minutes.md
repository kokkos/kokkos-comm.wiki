Attendance: Carl, Stephen, Evan, Nicole, Cedric, Gabriel

## Supercomputing

## Is anyone blocked

- Cedric: many PRs probably already fixed (Carl's especially)
- Cedric: dev containers PR -> simplify dev experience -> someone should try
  - then integrate with spack
- Gabriel: Carl should get RCCL caught back up with the NCCL fixes (see (1) above)

## Spack

- Cedric: Kokkos Comm recipe merged
  - default is our release, or you can do `@develop` and get the latest
  - use spack to install the MPI flavors and any other deps of kokkos comm with spack

## Stream Triggering (Evan / Nicole) 

- Evan/Nicole: stream triggering behind the Channel API. Working in a test, moving on to more examples next.
  - Channel API has some partitioned capability, but maybe the real benefit is the persistence stuff.

## MPC Backend (Hugo)

- proof-of-concept, targeting something lower than MPI
- found some bugs in MPC thanks to this effort

## Proxy Apps MiniFE
- Carl: MiniFE port in progress
- Ideas perhaps
  - Cabana -> Parthenon, not sure how much Cabana is used
  - Gizmo: Caltech project, Kokkos + MPI

## RAMC (Carl)
- Working with Whit Schonbein @ SNL on some RMA experiments + integration with Kokkos

## Kokkos Comm error handling (Remi)
- error type
    - internal error or backend error
- return std::expected rather than request
- what to do with distributed errors (one rank has an error)
- bounds checks in API calls (e.g. allreduce send/recv same size) -> distributed error problem
    - can we also handle this in a distributed way?
    - levels of runtime safety that can be enabled / disabled

## RCCL (CEA? / Carl)

- Gabriel fixed NCCL, needs copy-paste over to RCCL

Gabriel working on Ph.D thesis

Cedric
- CEA intern porting a mini-app used for summer school
    - Kokkos + MPI / Kokkos + NCCL / Kokkos + Kokkos Comm (we can compare!)

Stephen
- parallel std::exec at Liege and SNL, Stephen trying to get everyone talking

