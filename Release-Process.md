# NEWS 2024-11-19

Changes ongoing in https://github.com/eclipse-kuksa/kuksa-python-sdk/pull/37

Changes in workflow if/when merged

* You create a PyPI-release and Draft github release by uploading a tag of the form X.Y.Z* to the repo
* That will trigger build and upload of pypi-release
* It will also create a draft github release
  * When done, visit it and generate release notes as appropriate
  * Then publish it




# Old wiki below






See also https://github.com/eclipse/kuksa.val/wiki/Release-Process

See also content of previous releases

# Checklist

- [ ] Make sure we are feature complete
- [ ] Check links
- [ ] Update dependencies
- [ ] Create kuksa-client PyPI pre-release 
- [ ] Perform testing
- [ ] Create local release tag
- [ ] Upload "official" PyPI release
- [ ] Update kuksa.val.feeder components to use new PyPI release and test them
- [ ] Feeder test passed (Not Alpha components/features)
- [ ] Create github tag for repo
- [ ] Docker containers have been triggered and generated and tested for both this repo and feeders
- [ ] Create github pre-release of this repo
- [ ] Create github pre-release of kuksa.val.feeders
- [ ] Merge release-branches (if used) back to master/main
- [ ] Project lead informed
- [ ] Official release approval received
- [ ] Releases transformed to official releases

# Release Process in short

1. Merge all functional changes that should be included
2. Create a PyPI pre-release of kuksa-python-sdk (needed for sanity checks)
3. Perform testing according to https://github.com/eclipse/kuksa-python-sdk/wiki/Release-Testing
4. When all findings are corrected and if needed retested, then tag and upload a tag
5. Create an official PyPI release of kuksa-client
6. Update kuksa.val.feeders to use the new official PyPI release (remove `--pre, set version, regenerate from `*.in`) and do some sanity check
7. If it works create a Github pre-release
8. Ask project owners to review and approve release, When done transform to real release

# Make sure we are feature complete

No remaining important PRs or issues?

# Check links

The commands below can be used to verify that links in markdown files works as expected

`npm install -g markdown-link-check`

`find . -name \*.md -print0 | xargs -0 -n1 markdown-link-check`

Or stricter:

`markdown-link-check -q -a 403,200,404 *.md`

To check all but ignore third party (submodule) code do from root repo folder:

`find . -name \*.md  -print0  | xargs -0 -n1 markdown-link-check -q -a 403,200,404`

# Update Dependencies

For all releases except patch releases we intend to update dependencies to latest.
(Unless there is a good reason not to do it).
The reason for this is that it is more likely that security vulnerabilities (if detected) will be fixed on recent releases.

First step is to update versions in `pyproject.toml` and `setup.cfg` if needed. For `grpcio-tools` it is important to use compatible versions in `pyproject.toml` (which controls which version tuse when generating grpc files) and `setup.cfg` (which indirectly through generated `requirements.txt` controls which version to use in runtime.) 

```console
cd kuksa-client
pip-compile --upgrade --resolver=backtracking setup.cfg
pip-compile --upgrade --extra=test --output-file=test-requirements.txt --resolver=backtracking setup.cfg
```

Trigger builds manually

![image](https://github.com/eclipse/kuksa.val/assets/30996601/9da01e3d-865b-4c4c-b2b2-0b6f822fc1a1)

In total four builds, below plus kuksa-val:

![image](https://github.com/eclipse/kuksa.val/assets/30996601/0e7f1e03-e2bb-4682-ab3b-e45cdb5106f0)


Do the same for [feeder](https://github.com/eclipse/kuksa.val.feeders/wiki/Release-Process#create-docker-releases)


# Creating Releases/Pre-releases for kuksa-client

For testing purposes [kuksa.val.feeders](https://github.com/eclipse/kuksa.val.feeders) may need pre-releases of the [kuksa-client](https://github.com/eclipse/kuksa.val/tree/master/kuksa-client) Python package. This can be done as follows.

[Pep 0440](https://peps.python.org/pep-0440/) describes Python versioning scheme. An alpha-release can be uploaded as a pre-release to pypi.

To create a pre-release a clean tagged repository is needed. Note that the whole repository needs to be clean even if you are to only create a kuksa-client pre-release.

```console
cd ~/kuksa.val
# Or do a "git status" and check that it reports a clean status
git clean -fdx
git tag -a 0.4.0a1
```

The pre-release identifier (`a1` above) shall follow PEP versioning rules. As of now we have started with `a1`, i.e. `a0` has not been used.

You can check that you get the wanted version like below. If you get something saying `post` or `dirty` your repository is likely not clean or you have not tagged the latest commit. The warning comes from [pyproject.toml](https://github.com/eclipse/kuksa.val/blob/master/kuksa-client/pyproject.toml) but does not have any effect.

```console
user@debian:~/kuksa.val/kuksa-client$ pip install setuptools-git-versioning
user@debian:~/kuksa.val/kuksa-client$ python -m setuptools_git_versioning
[2023-04-13 10:51:37,352]  WARNING: tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
[2023-04-13 10:51:37,481]  WARNING: tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
0.4.0a1
```
Then you can build the distribution like this. Make sure that the end-result will have names similar to this.

```console
user@debian:~/kuksa.val/kuksa-client$ rm -rf dist 
user@debian:~/kuksa.val/kuksa-client$ python -m build
tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
* Creating virtualenv isolated environment...
* Installing packages in isolated environment... (grpcio-tools>=1.46.0, setuptools-git-versioning, setuptools>=42, wheel)
* Getting build dependencies for sdist...
tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
Matched 0.4.0a1
Matched 0.3.1
Matched 0.3.0

< lot of lines removed >

removing build/bdist.linux-x86_64/wheel
Successfully built kuksa_client-0.4.0a1.tar.gz and kuksa_client-0.4.0a1-py3-none-any.whl
```
The result can be uploaded to pypi or to the pypi test repository, if you have the rights to do so. Uploading to testpypi may have limited values for released packages.

```console
python -m twine upload --repository testpypi dist/*
python -m twine upload --repository pypi dist/*
```

To be able to upload you need a config file, similar to this one:
```console
user@debian:~/kuksa.val/kuksa-client$ more ~/.pypirc
[distutils]
  index-servers =
    pypi
    testpypi

[testpypi]
  username = __token__
  password = pypi-<token content>
  
  
[pypi]
  username = __token__
  password = pypi-<token content>
```

If successful it will be shown as a pre-release at pypi

![image](https://user-images.githubusercontent.com/30996601/231711020-2f0f1263-68f9-4f58-8231-18b2abe64483.png)


By default pip does not install pre-releases, so you need to specify that with `--pre`. Just requesting kuksa-client to be installed will result in the latest stable release will be used:

```console
user@debian:~/kuksa.val/kuksa-client$ pip install kuksa-client
Defaulting to user installation because normal site-packages is not writeable
Collecting kuksa-client
...
Successfully installed kuksa-client-0.3.1
```

```console
user@debian:~/kuksa.val/kuksa-client$ pip install --pre kuksa-client
Defaulting to user installation because normal site-packages is not writeable
Collecting kuksa-client
...
Successfully installed kuksa-client-0.4.0a1
```
pip supports specifying multiple repositories, but if a package name exists in both only the official pypi repository will be checked.

```console
# This will only check for kuksa-client in https://pypi.org/simple/
pip3 install --pre --index-url https://test.pypi.org/simple/  --extra-index-url https://pypi.org/simple/ kuksa-client==0.4.0a1

# This will use kuksa-client from test.pypi
pip3 install --pre --index-url https://test.pypi.org/simple/  kuksa-client==0.4.0a1
```

## Using pre-releases in kuksa.val.feeder

To be able to use a pre-release two things must be modifed. The first version dependency like in [requirements.in](https://github.com/eclipse/kuksa.val.feeders/blob/main/dbc2val/requirements.in). There the dependency must be changed so it includes or possibly even require a newer version. For the `0.4.0a1` example the version requirement `kuksa-client ~= 0.3.0` must be changed, for example to `kuksa-client >= 0.4.0a1`. That will accept any 0.4.* release (we hope), including pre-releases. Specifying `kuksa-client ~= 0.4.0` does not work.

The [requirements.txt](https://github.com/eclipse/kuksa.val.feeders/blob/main/dbc2val/requirements.txt) file must be regenerated considering pre-releases.

```console
pip-compile --upgrade --pre requirements.in
```

Finally any file using `pip install` must be updated to also include pre-releases, like [Dockerfile](https://github.com/eclipse/kuksa.val.feeders/blob/main/dbc2val/Dockerfile)

```
RUN /opt/venv/bin/python3 -m pip install --upgrade pip \
    && pip3 install --pre --no-cache-dir -r requirements.txt
```

*Creating alpha PyPI packages is only needed if you cannot test with a locally installed kuksa-client package, for instance to build docker containers!*

## How to create kuksa.val.feeder releases.

See https://github.com/eclipse/kuksa.val.feeders/wiki/Release-Process

# Create KUKSA.val Github release

* Tag the repo and upload tag
* Hopefully this will trigger builds of at least databroker and databroker-cli and publish new docker containers
* Fetch `*.zip` binaries for databroker and databroker-cli

Take latest arm64/amd64 images from latest build on `master` (or the right tag)

https://github.com/eclipse/kuksa.val/actions/workflows/kuksa_databroker_build.yml

https://github.com/eclipse/kuksa.val/actions/workflows/kuksa_databroker-cli_build.yml

I.e. in total 4 *.zip files shall be downloaded and added to the release

* Create a pre-release based on tag.
* For now, as long as repo has not been split, the release name shall be `KUKSA.val X.Y.Z Release`
* Manually select previous release and generate release notes
* Copy instructions based on previous release (part above `## What's Changed`), i.e. information on how to fetch from docker
* Also say something about the included *.zip files
* Select "Set as a pre-release "

