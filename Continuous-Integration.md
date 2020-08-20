1. Any and every artifact sent out externally or internally in the company should have an unique version that identifies it, for release notes, testing, bug reporting etc. There should never be two artifacts with the same version.
1. Any and every artifact sent out externally or internally in the company should have a tag that identifies the corresponding source set. Any problem with the artifact should allow us to see exactly what sources were used to build it, without any doubts or uncertainty
1. Builds should always be repeatable: every build of the same commit should result in the same binary code, same libraries, same resources: this will help us to re-create a debug version of an artifact and will guarantee the behaviour is the same.


No manual build (created on dev's machine) should ever be sent to anyone. Some of the possible issues are:
* code status is not under control - we don't really know if the repo was up to date, all git sub-modules at the right commit, if the dev had some changes under test
* build variants are not under control - a different variant could be built
* automated tools not run: no Unit Tests and no other code analysis tools are executed - Spotess / Detekt / klint / sonarqube

So the build is not repeatable, so any unexpected behaviour might be complex to associate with a specific code because we are not sure we know what source code was used.

# Dependencies
Automatic version selection from gradle should not be used (f.i. implementation 'com.lokalise.android:ota-sdk:1.+') because this will make the build not reproducible: when we try to rebuild the same commit the version might have changed and there is no way to know for sure what version was used originally. If we had a bug in production we might have no way to debug it or reproduce the same bug or behaviour.