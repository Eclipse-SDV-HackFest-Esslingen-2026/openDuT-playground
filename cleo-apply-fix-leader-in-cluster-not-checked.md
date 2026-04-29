# CLEO Apply Challenge

→ We found this problem during the Hackfest, but didn't have time to tackle it there. Moved into [issue #495](https://github.com/eclipse-opendut/opendut/issues/495).

---

Currently, it is possible with `opendut-cleo apply` to specify a leader peer that isn't even in the cluster (in fact, presumably, any random UUID can be specified).
This should be blocked by the backend in `opendut-carl/src/manager/cluster_manager/create_cluster_descriptor.rs`.

Think about what it means when a peer is 'contained' in a cluster. How can you check that the leader peer is part of the cluster?

You can find a sample configuration for `opendut-cleo apply` in the openDuT repository under `.ci/cargo-ci/src/packages/carl/cargo-ci-carl-push-samples.yaml`.


* [x] Introduce a proper error type to allow reacting to this error in CLEO.
  (Prepared this in advance, because it's just boilerplate.)


* [ ] Fork the openDuT repository, clone it onto your laptop and then checkout the branch: `cleo-apply-fix-leader-in-cluster-not-checked`



* [ ] If the leader peer is not part of the cluster, we will need to return a `CreateClusterDescriptorError::LeaderNotInCluster` error.
      Before you start implementing, write a unit test.


* [ ] Run CARL locally with `cargo carl`.
      Run CLEO with `cargo cleo apply`.
      Modify the sample configuration to use a non-existing leader ID, then pass it into `cargo cleo apply` to test what happens.



* [ ] Remove the comment `//TODO: check if peer exists` in CLEO. 😅
