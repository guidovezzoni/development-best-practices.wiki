No manual build (created on dev's machine) should ever be sent to anyone. Some of the possible issues are:
* code status is not under control - we don't really know if the repo was up to date, all git sub-modules at the right commit, if the dev had some changes under test
* build variants are not under control - a different variant could be built
* automated tools not run: no Unit Tests and no other code analysis tools are executed - Spotess / Detekt / klint / sonarqube

So the build is not repeatable, so any unexpected behaviour might be complex to associate with a specific code because we are not sure we know what source code was used.

