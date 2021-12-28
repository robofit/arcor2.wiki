This guide is mainly for maintainers of the repository and documents procedures that are necessary to make (high-quality) releases.

## Before Release

* Make sure `VERSION` and `CHANGELOG.md` files are up-to-date and in sync.
* Never release locally modified stuff - first merge changes and then do a release (to make sure that CI is happy).
* Make sure that there are no cyclic dependencies between packages (not checked so far by CI).

## Release Itself

github release, pip, docker images, docker hub

## After Release

* Update the main [README](/robofit/arcor2/blob/master/README.md#releases).
* Update `docker-compose.yml` files with new versions of services.