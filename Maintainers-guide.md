## PyPI

Set up `.pypirc` to have both `pypitest` and `pypi`.

Always first test changes on `pypitest` before making changes to `pypi`.

To register a project or update its metadata run:
```
python setup.py register -r pypitest
```

To upload a new release:
```
python setup.py sdist upload -r pypitest
```

### Also see:

* [How to submit a package to PyPI](http://peterdowns.com/posts/first-time-with-pypi.html)
* [Migrating to PyPI.org](https://packaging.python.org/guides/migrating-to-pypi-org)
