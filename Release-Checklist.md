# Release Checklist

Before releasing a new version of `rl-envs-forge`, follow these steps:

- [ ] Ensure all new features have associated documentation and tests.
- [ ] Verify all tests pass on all supported platforms.
- [ ] Update UML diagrams using the 'docs/diagrams/generate_diagrams.bat'.
- [ ] Update the sphinx documentation pages.
- [ ] Review and update the `CHANGELOG.md` with details of the new release.
- [ ] Update the version number in `pyproject.toml`.
- [ ] Confirm that GitHub Actions CI/CD has run successfully.