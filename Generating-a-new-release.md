Steps to build and release a new version of flake8-spellcheck

- tag the version using `git tag -a`
- run `pyproject-build`
- run `twine upload dist/flake8-spellcheck-<version>.tar.gz dist/flake8_spellcheck-<version>-py2.py3-none-any.whl`