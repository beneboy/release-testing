# release-testing

A minimal package to test publishing to PyPI. It prints `hello world` on import.

```sh
pip install release-testing
python -c "import release_testing"
```

## Release

1. Bump `version` in `pyproject.toml` and commit.
2. Create a GitHub release with a tag such as `v0.1.0`.
3. The `publish.yml` workflow builds the package and uploads it to PyPI.
