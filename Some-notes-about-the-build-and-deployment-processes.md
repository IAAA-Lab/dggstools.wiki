# Build, package and deploy

Alpha versions are automatically packaged and released in GitHub releases for each successful build (see `ci.yml`). The corresponding commits are automatically tagged. The version includes a base version (e.g. `0.1.0`) which is defined in `pyproject.toml`, an a and a date as YYYYMMDDHHMM (e.g. `0.1.0a202405100000').

Stable versions (those intended for publishing on pypi) are generated when a commit tagged with a version starting with 0 or 1 is pushed (see `ci-stable-release.yml`). 

If you want to release a stable version:
1. Make sure theat the `version` value in pyproject.toml is what you want.

```
git tag -a VERSION_YOU_WANT -m "Tag message"
git push origin VERSION_YOU_WANT
```

2. Wait for the CI to finish. The `whl` (built distribution package) and `tar.gz` (source distribution package) files should be in the releases in GitHub. 
3. You can now upload them to testpypi and install from there to make sure it works:

  - Configure you .pypirc file with the proper API token in your $HOME (see <https://test.pypi.org/help/#apitoken>).
  - Make sure you have your `tar.gz` and `whl` files (and nothing else) in the `dist` folder.
  - Make sure you have twine installed (it is included in the `requirements_dev.txt`).
  - `python3 -m twine upload --repository testpypi dist/*`
  - Create a virtual env, source it and install: `python3 -m pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple dggstools`. The --extra-index-url allows the dependencies of dggstools to be installed from pypi while dggstools is itself deployed in test-pypi (test-pypi does not have the required deps).

4. If it works, you can now upload to the pypi register.

5. Now you should increment the `version` value in pyproject.toml.

## Notes, gotchas, issues...
- Fiona has binary dependencies on GDAL. Fiona has wheel packages in pypi that include those, but not for every environment. For example, to make `pip install dggstools` work immediately on Ubuntu 24.04 we had to bump the fiona version we were using (which worked fine in Ubuntu 22.04). Something similar happens with matplotlib, shapely and possibly other packages.



