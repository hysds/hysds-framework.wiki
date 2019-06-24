HySDS core releases are located at https://github.com/hysds/hysds-framework/releases. Automated CI/CD builds are performed using CircleCI and corresponding docker images are pushed to DockerHub.


## Docker Image Release Matrix
| tag | description | CI/CD job | repo | trigger |
| --- | ----------- | --------- | ---- | ------- |
| `v\d+\.\d+\.\d+-.+` | explicit semantic version tag of the latest release version as specified at https://github.com/hysds/hysds-framework/releases | https://circleci.com/gh/hysds/hysds-framework | https://github.com/hysds/hysds-framework/ | creation of a release |
| `latest` | tag that points to the latest release version as specified in the previous entry above (`v\d+\.\d+\.\d+-.+`) | same as above | same as above | same as above |
| `weekly` | tag that points to the latest weekly build of the develop branch | https://circleci.com/gh/hysds/hysds-dockerfiles | https://github.com/hysds/hysds-dockerfiles/ | weekly scheduled build |
| `develop` | tag that points to the latest build of the `develop` branch | https://circleci.com/gh/hysds/hysds-dockerfiles | https://github.com/hysds/hysds-dockerfiles/ | commits or PR merges to the `develop` branch |
