# Build, package and deploy

Alpha versions are automatically packaged and released in GitHub releases for each successful build (see `ci.yml`). The corresponding commits are automatically tagged. The version includes a base version (e.g. `0.1.0`) which is defined in `pyproject.toml`, an a and a date as YYYYMMDDHHMM (e.g. `0.1.0a202405100000`).

Stable versions (those intended for publishing on pypi) are generated when a commit tagged with a version starting with 0 or 1 is pushed (see `ci-stable-release.yml`). 

If you want to release a stable version:
1. Make sure that the `version` value in pyproject.toml is what you want.

2. Configure you .pypirc file with the proper API token in your $HOME (see <https://test.pypi.org/help/#apitoken>).

3. Once tested, build in your computer:
  - `python -m build`

4. Upload to test-pypi and install from there:
  - Make sure you have your `tar.gz` and `whl` files (and nothing else) in the `dist` folder.
  - Make sure you have twine installed (it is included in the `requirements_dev.txt`).
  - We are using twine. Make sure you have a `.pypirc` file in your `$HOME` with the required tokens for test-pypi.
  - `python3 -m twine upload --repository testpypi dist/*`
  - Spin up a clean VM (optional), create a virtual env, source it and install: `python3 -m pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple dggstools`. The --extra-index-url allows the dependencies of dggstools to be installed from pypi while dggstools is itself deployed in test-pypi (test-pypi does not have the required deps).

5. If the previous step does not work, make the necessary changes (e.g., you might need to update the versions of some requirements), and do not forget to increse the verion number in `pyproject.toml` before uploading again to test-pypi.

6. Now you can build on the CI. After making sure that the version in `pyproject.toml` is the right one (you have been changing this to make the previous tests):
```
git tag -a VERSION_YOU_WANT -m "Tag message"
git push origin VERSION_YOU_WANT
```

7. Wait for the CI to finish. The `whl` (built distribution package) and `tar.gz` (source distribution package) files should be in the releases in GitHub. 

8. If it works, you can now upload those two files to the pypi register. 
  - Make sure to have a `.pypirc` file in your `$HOME` with the required tokens for pypi, and use twine as before (but without specifying the registry).
  - **Including this step in the CI is pending work**.

9. Now you should increment the `version` value in pyproject.toml so the following alpha releases have updated version numbers.

## Notes, gotchas, issues...
- Fiona has binary dependencies on GDAL. Fiona has wheel packages in pypi that include those, but not for every environment. For example, to make `pip install dggstools` work immediately on Ubuntu 24.04 we had to bump the fiona version we were using (which worked fine in Ubuntu 22.04). Something similar happens with matplotlib, shapely and possibly other packages.



