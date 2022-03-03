# Release

- [ ] Create a GitHub Project for the _next_ release
- [ ] Update the `HERMES_VERSION_*` variables in `CMakeLists.txt`
- [ ] Update `PROJECT_NUMBER` in `Doxyfile.in`.
- [ ] Update the version number in the `project` function in the `CMakeLists.txt` files for
  - [ ] stdio adapter
  - [ ] posix adapter
  - [ ] mpi-io adapter
  - [ ] buffer pool visualizer
  - [ ] VFD
  - [ ] pubsub adapter
- [ ] Tag the release
- [ ] To make release note generation as automated as possible, make sure relevant pull requests that are part of the release have proper labels and and titles, as that information will show up directly in the generated release notes in the next step.
- [ ] Draft a release on Github. Click `auto-generate release notes` and edit the result as necessary. 
- [ ] Rebuild the docker containers
- [ ] Copy/move ideas to the project for the next release
- [ ] Close and archive the project for the _current_ release
- [ ] Merge the latest release branch of the wiki into the wiki `master` branch, and create a wiki branch for the next release.
- [ ] Make an announcement in the Hermes topic of the HDF forum.