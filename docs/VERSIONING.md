# Versioning and releases

## Current release status

There are currently no published GitHub Releases for this repository. No application version number is asserted by this document.

## Release process

When a version is ready:

1. Choose and document a version number.
2. Update `CHANGELOG.md` with user-visible changes.
3. Build and test the Windows application from a clean checkout.
4. Test the server and web interface on the platforms claimed in the setup guide.
5. Create a Git tag and a GitHub Release.
6. Attach distributable build artifacts and provide checksums where practical.
7. Keep older releases available unless there is a security or legal reason to remove them.

Use semantic versioning (`MAJOR.MINOR.PATCH`) once the project adopts a stable public version baseline. Do not label an untested build as a stable release.
