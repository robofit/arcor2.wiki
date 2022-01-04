This guide is mainly for maintainers of the repository and documents procedures that are necessary to make (high-quality) releases.

## Before Release

* Make sure `VERSION` and `CHANGELOG.md` files are up-to-date and in sync.
* Never release locally modified stuff - first merge changes and then do a release (to make sure that CI is happy).
* Make sure that there are no cyclic dependencies between packages (not checked so far by CI).

## Release Itself

1. Create a github release for each released package with a name PACKAGE_NAME/VERSION (e.g. arcor2_execution/0.19.3)
2. Build docker packages using the script docker/build.sh and upload them to the dockerhub
    1. Firstly, a base image needs to be build using `sudo sh build.sh BASE_IMAGE_NAME` (needs to be done only when some major changes happens, e.g. python or pants version is changed) 
    2. Secondly, any other docker image could be build, using `sudo sh build.sh BASE_IMAGE_NAME SERVICE_NAME_1 SERVICE_NAME_2 SERVICE_NAME_N` (notice that BASE_IMAGE_NAME needs to be the same for both commands)
    3. The current list of available services is: arserver build execution execution-proxy kinect-azure mocks devel dobot calibration upload-fit-demo upload-kinali upload-builtin 
    4. All images will be build with the tag corresponding with the version of the package 
    5. Using the command `sudo sh build.sh` without any parameters will print a help
    6. To upload a docker image use `docker image push SERVICE_NAME:SERVICE_VERSION` (e.g. docker image push arcor2/arcor2_arserver:0.19.0) or use a docker/upload.sh script (you need to edit it and keep there only service you want to upload - corresponding tag will be automatically loaded from VERSION file)
    7. To be able to upload a image to dockerhub, you need to be loged in using `docker login` 
3. Create python packages and upload them to git
    1. To create one package, use `./pants package src/python/SERVICE_NAME:SERVICE_NAME_dist` (replace SERVICE_NAME with actual name of the service, e.g. ./pants package src/python/arcor2_mocks:arcor2_mocks_dist)
    2. To create all packages at once, use `./pants filter --target-type=python_distribution :: | xargs ./pants package`
    3. All packages will be created inside *dist* folder
    4. To upload package to the test server (for verification), use `twine upload --repository testpypi PACKAGE_NAME` 
    5. To upload package to the pypi server (for distribution), use `twine upload --repository pypi PACKAGE_NAME` 
    6. Notice there are two files for each package, .whl and .tar.gz, both of them needs to be uploaded, so you could use an asterisk to upload both at once, e.g. `twine upload --repository testpypi arcor2_execution-0.19.3*` will upload both arcor2_execution-0.19.3-py38-none-any.whl and arcor2_execution-0.19.3.tar.gz files
    7. To upload the packages, you need credentials for robo_fit
    8. WARNING - once you upload a package with certain version to the pypi, it could not be updated anymore and you will have to release a new version, so make double sure you upload the correct package 
4. Update the "Releases" section in the main README

## After Release

* Update the main [README](/robofit/arcor2/blob/master/README.md#releases).
* Update `docker-compose.yml` files with new versions of services.