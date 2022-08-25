# Release

- [ ] Create a GitHub Project for the _next_ release
- [ ] Update the `HERMES_VERSION_*` variables in `CMakeLists.txt`
- [ ] Update `PROJECT_NUMBER` in `Doxyfile.in`.
- [ ] To make release note generation as automated as possible, make sure relevant pull requests that are part of the release have proper labels and and titles, as that information will show up directly in the generated release notes in the next step.
- [ ] Draft a release on Github. Click `auto-generate release notes` and edit the result as necessary. Fill in the new tag, and select "Create new tag x.x.x on publish" so that Github will automatically tag the release when it is published.
- [ ] The docker containers will be automatically built and pushed to docker hub whenever a new tag is added. Check the CI actions to make sure there were no errors.
- [ ] Copy/move ideas to the project for the next release
- [ ] Close and archive the project for the _current_ release
- [ ] Merge the latest release branch (if one exists) of the wiki into the wiki `master` branch.
- [ ] Make an announcement in the Hermes topic of the HDF forum.
- [ ] Send Lori a note for the next HDF5 newsletter.