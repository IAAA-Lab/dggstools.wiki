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

  1. Configure you .pypirc file with the proper API token in your $HOME (see <https://test.pypi.org/help/#apitoken>).
  2. Make sure you have your `tar.gz` and `whl` files (and nothing else) in the `dist` folder.
  3. Make sure you have twine installed (it is included in the `requirements_dev.txt`).
  4. `python3 -m twine upload --repository testpypi dist/*`

4. If it works, you can now upload to the pypi register.

5. Now you should increment the `version` value in pyproject.toml.



