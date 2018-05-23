## Background info
* [How to submit a package to PyPI](http://peterdowns.com/posts/first-time-with-pypi.html) -> old setup, check new API here: [migrating-to-pypi-org](https://packaging.python.org/guides/migrating-to-pypi-org/)
* requires `python>=3.5.3`

## Release new package version
### on Test PyPI
1. `python3 setup.py register -r pypitest`
1. `python3 setup.py sdist upload -r pypitest`

### on Live PyPI
1. `python3 setup.py register -r pypi`
1. `python3 setup.py sdist upload -r pypi`
