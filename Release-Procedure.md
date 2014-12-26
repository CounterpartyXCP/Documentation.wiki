== Release Procedure == 
**@adamkrellenstein:**
* Update `CHANGELOG.md`
* Update `lib.config.py`: `VERSION_*`
* Update `protocol_changes.json` (if necessary)
* Tag and Sign Release
* Merge branch into both `master` and `develop`.
* Rebase `gh-pages` to `master`
* Write [Release Notes](https://github.com/CounterpartyXCP/counterpartyd/releases)

**@ivanazuber:**:
* Post to [Official Forums](https://forums.counterparty.io/discussion/445/new-version-announcements-counterparty-and-counterpartyd), Skype, [Gitter](https://gitter.im/CounterpartyXCP)
* Post to social media
* SMS and mailing list notifications


== Release Procedure (alternate) ==

Preceding a new version release, the following should occur:

* The unit test suite in counterpartyd should be run (normally this is run before each commit of counterpartyd). Moreover, the unit test suite should be enhanced to support any new functionality added to the product, or cover edge cases from any bugs found.
* Functional/integration QA testing is conducted on the up-to-date versions of code in each respective develop branch, to ensure all updated functionality works as possible, and there are no regressions. The team maintains a separate staging server to accomplish this.
* API documentation in the '''develop''' branch is updated with any backwards-incompatible changes
* A release announcement is made at least 2 days prior to the release, announcing the new functionality, any bugfixes present, as well as any backwards incompatible changes or factors that users should be aware of when upgrading from the current version in '''master'''
* On the day of release, '''develop''' is merged into '''master''' by one of the core Counterparty developers and the merge is announced on the Counterparty forum thread, as well as any other relevant channels. Counterparty developer support handles any migration challenges or concerns throughout this process.

[https://forums.counterparty.co/index.php/topic,445.0.html Thread with new version announcements] is available at forums.counterparty.co. 

== Backwards Incompatible API Changes ==

There will be no incompatible API pushes that do not either have:
# A well known set cut over date in the future
# Or, a deprecation process where the old API is supported for an amount of time

== Branches ==
All Counterparty code repositories have two primary branches:

* '''develop''': The develop branch is meant to contain changes that are “good to go” for the next update to master. By this, we mean that the changes are either of a bug-fix nature, or new features that are tested and working.

* '''master''': The master branch is meant to contain the current production-ready version of the product. Commits are only applied to master in one of two situations:
** New Version Release: The commit is a merging of the develop branch into master, which is done when a new version of the product is released. We target approximately every two weeks for this.
** Hot Fix: The commit is a “hot fix”, or a focused, high priority fix to address an urgent issue or bug in the production software.

New feature development, where the creation of the feature will take more than one or two commits, should be done on a separate branch, and merged into the '''develop''' branch when completed. This will best keep develop in a clean, complete state, and ready to be merged into '''master''' once adequate QA testing is complete.