The following steps are needed in order to make a new release:

1. Update the version in `configure.ac`, and add release notes to `NEWS.md`.
2. Stage the changes, and commit via something like `git commit -m "Release version 1.x"`.
3. Tag the release: `git tag -a v1.x -m "Release 1.x"`.
4. Push to the testing branch: `git push origin master:testing`. Make sure the build is successful.
5. Push the release, with tags: `git push && git push --tags`.
6. Clean files, then package into a tarball: `make squeaky-clean && ./autogen.sh && ./configure && make dist`.
7. Draft a new release by copying the release notes from `NEWS.md`, and upload the tarball. If it looks good, publish the release.
8. Update the website on the `gh-pages` branch. Update the version number in `_layouts/main.html`, and if needed, regenerate the manpage with `pandoc --shift-heading-level-by=1 -f markdown-smart mp3fs.1.md -o mp3fs.1.html`. Commit with `git commit -m "Update site for version 1.x"`, then `git push`.
9. Finally, push docker images: `docker buildx build --platform linux/amd64,linux/arm64 -t khenriks/mp3fs -t khenriks/mp3fs:1.x --push -f docker/Dockerfile .`.