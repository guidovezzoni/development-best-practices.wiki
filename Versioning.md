<Work In Progress>

# Release versioning

There are multiple standards to label a version: semver (maj.min.patch) or date (yyyy.mm.dd) or others. Sometimes there are mixed version (yyyy.min.patch)

Release versioning should generally follow the semver paradygm, some reasons:
* it helps users/QA/PO in identifying quickly the content of the build in terms of features and fixes
* releases might not be ordered correctly in test comparison - f.i. instance using yyyy.dd.mm or yyyy.m.d
* date-based labelling cannot handle multiple version in the same day: f.i. when we have a serious and easy to fix bug
* special version cannot be identified correctly
* if the release is delayed it could require its name to be changed - f.i. a end of year release
* easier to compare the content of two releases: f.i. having to chose between `5.2.0` and `5.2.1` is much easier than between `2020.06.15` and `2020.06.16`

# CI versioning
<Work In Progress>


For more info:
* https://semver.org/
* https://developer.android.com/google/play/publishing/multiple-apks#ordering-version-codes
* https://medium.com/@maxirosson/versioning-android-apps-d6ec171cfd82