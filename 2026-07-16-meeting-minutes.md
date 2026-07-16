**Attendees:** Carl, Gabriel, Nicole, Evan, Kaelyn

## General Topics

Bill Gropp's MPI lectures: https://wgropp.cs.illinois.edu/courses/cs598-s16/index.htm

- Add persistence to core API
    - Can we just default to this everywhere? Does the core API always have a persistent feel to it? Or does Kokkos Comm manage this internally?
    - RMA also has a persistent flavor - establish windows, and then use them for future communications
    - MPI Windows / NCCL RMA / Sandia RAMC, maybe a common interface over those

- Stream Triggering
   - Evan: 20 minutes on stream triggering on July 30th

Changelog (post 0.1)
  - Cedric will give this a try, follow up after his absence
  - `changelog.md`, modified when we merge a PR
    - When you open a PR, you get a number -> add a commit to your PR that adds the PR to the changelog

* Planning for 0.2 (end of June, PASC):
  - [x] static_assert on GPU buffers in MPICH
  - [ ] fix MPI detection in cray-mpich (Carl)
    - [x] Workaround at configure time to say that MPI is MPICH
  - [ ] Non-GPU-aware MPI host staging (Gabriel)
    - staging / packing / etc logic is repeated everywhere, working on abstraction
  - [ ] Spack package recipe (Cedric)
    - draft PR open in spack repo (https://github.com/spack/spack-packages/pull/5078)
  - [ ] NCCL and MPI results from the same code (Gabriel)
    - [x] OSU-style latency benchmark (MPI + NCCL enabled at the same time)
      - Gabriel: some overhead from fence in MPI backend (hopefully not present in stream-triggered backend)
      - Open draft PR so Nicole can use (Gabriel)
    - [ ] Heat3D benchmark in her fork -> opened [#231](https://github.com/kokkos/kokkos-comm/pull/231) (Nicole)
  - [ ] Blog post (Carl)
  - [x] Fixing documentation (Carl)
    - Cedric opened [\#201](https://github.com/kokkos/kokkos-comm/issues/201)
    - Things have been partially addressed in multiple PRs that have been merged recently
  - [ ] miniFE port (Carl)
  - [ ] Lulesh port (Gabriel + minions)
    - port is working, but not 1-1 of existing code (some refactor, etc)
  - [ ] Stream Triggering (Evan)
  - [ ] MPICH + CUDA test runner (Carl)
  - [ ] Known Issues in documentation

- Initialize NCCL once per test binary rather than once per test. Improves run time a lot.

## Carried forward from last time

* Updates on CI dev container? (Cedric)
  * draft PR open

## Round Table

- Evan
    - Stream triggering works with ping-pong
        - some CXI error when the Packer is introduced
