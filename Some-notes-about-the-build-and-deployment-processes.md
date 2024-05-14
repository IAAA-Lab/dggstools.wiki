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
3. You can now upload them to pypi (**document this process and, when it is clear, automate**).
4. Now you should increment the `version` value in pyproject.toml.



