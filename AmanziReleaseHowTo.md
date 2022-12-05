## Notes on how to Release Amanzi

1. Once the development (code, User Guide, etc.) is frozen, cut a branch:
    - `git checkout -b amanzi-X.Y`
    - `git push --set-upstream origin amanzi-X.Y`

   Note:  This step is skipped for a patch release.

2. On the new branch update any static information related to the release:
    - edit tools/cmake/AmanziVersion.cmake to update static version info.

3. Go to github [Releases](https://github.com/amanzi/ats/releases) and “draft a new release”
    - Tag = `amanzi-X.Y.Z`
    - @target branch = `amanzi-X.Y`
    - release name = `Amanzi Release X.Y.Z`

4. On master, create a tag amanzi-X.Y-dev 
    ```
    git tag -a amanzi-X.{Y+1}-dev -m “tag for development beyond version X.Y”
    git push origin amanzi-X.{Y+1}-dev
    ```