## Docker

The easiest way how to get the system running is to use published [docker images](https://hub.docker.com/u/arcor2) of our services. There are two docker-compose files that can be taken as an example:
- [fit-demo](/robofit/arcor2/tree/master/docker/fit-demo)
- [kinali-demo](/robofit/arcor2/tree/master/docker/kinali-demo) (requires access to private gitlab)

## PyPi

The Python packages are also published to PyPi (see [robo_fit](https://pypi.org/user/robo_fit/)), so they can be installed e.g. by using `pip install arcor2-arserver` and started manually from the terminal with a respective command as `arcor2_arserver`.

## Pants

The most suitable option for developers is to clone the (mono)repository and get [Pants](https://www.pantsbuild.org/) running. We mainly work with Ubuntu 18.04 (need to install Python 3.9), but Ubuntu 20.04 should be also fine. When used for the first time (e.g. with `./pants --version`), Pants initializes itself and gets all the dependencies with one exception, which is Azure Kinect SDK that is necessary for `pyk4a` library we use - there is an [installation script](/robofit/arcor2/blob/master/build-support/install_kinect_prerequisites.sh) for it, that needs to run in advance. However, if you don't need to work with Kinect, you may remove the [arcor2_kinect_azure](/robofit/arcor2/tree/master/src/python/arcor2_kinect_azure) directory and remove `pyk4a` from [3rdparty/requirements.txt](/robofit/arcor2/blob/master/3rdparty/requirements.txt) and from [3rdparty/constraints.txt](/robofit/arcor2/blob/master/3rdparty/constraints.txt). Please make sure to don't commit these changes.