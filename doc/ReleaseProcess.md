### COPASI Release Process

#### Preparing for a release:

While in your copy of the [COPASI repository](https://github.com/copasi/COPASI) with the development branch checked out execute: 
```
git checkout -b release/Version-#.## origin/develop
git push
```
where `#.##` is the appropriate version number. Further more you need to update the default branch in the the [Github workflow actions](https://github.com/copasi/build-system/tree/main/.github/workflows). An example commit can be found [here](https://github.com/copasi/build-system/commit/9e26a84483efe2cfef1994c60f1295e4b3a97cd1)

#### Creating a snapshot
While in your copy of the [COPASI repository](https://github.com/copasi/COPASI) with the release branch from above checked out create a build tag by executing:
```
gitTools/UpdateCopasiVersion --registerBuild
```
Clean the staging director on the COPASI tracker:
```
ssh copasi@tracker.copasi.org 'publish --purge'
```
Start the work flow actions [MacOS](https://github.com/copasi/build-system/actions/workflows/macos.yml), [Linux](https://github.com/copasi/build-system/actions/workflows/manylinux.yml), and [Windows](https://github.com/copasi/build-system/actions/workflows/windows.yml). After these finished successfully please logon to the copasi tracker with:
```
ssh copasi@tracker.copasi.org
```
Check whether all required packages are uploaded:
```
publish
```
If all required packages are uploaded e.g. `Release COPASI 4.49.312 (18 of 18)` execute:
```
publish --snapshot
uploadSnapshot
```
This creates the final packages and uploads them to [Google Drive](https://drive.google.com/drive/folders/1hJ60lCXxPM0OTAXrBLfGUuMHIk_CasQk). Finally please announce the new snapshots to [copasi-testers](mailto:COPASI%20Testers%20%3Ctesters@copasi.org%3E")