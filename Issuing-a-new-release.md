# Splunk Ruby SDK Release Instructions

These are instructions on the various steps necessary to cut out a new
release of the Splunk Ruby SDK. Even though the instructions are public,
these steps are only meant to be taken by the SDK maintainers.

### Prerequisites

* Update changelog.
* Run test suite on full test matrix (when it exists later on).
* Run all examples (when they exist later on).
* Run all dev.splunk.com code samples (when they exist later on).
* Remove old temporary branches. This includes feature branches, old release branches, and most branches that have been merged to develop.

### Release Steps

* Create release branch off of develop (`release/0.1`)
* Update the version number in `lib/splunk-sdk-ruby/version.rb`.
* Make sure the version number change didn't break anything:
    * Install the SDK in a clean VM and in a clean RVM instance of Ruby and clean gemset.
    * Run test suite.
    * Run the SDK examples (when they exist later).
* Merge to `master` locally. Ensure the commit message is "Release 0.1".
    * `git checkout master`
    * `git merge --no-ff -m "Release 0.1" release/0.1`
* Tag the above commit as `0.1`.
    * `git tag 0.1`
* Push the `master` and the `0.1` tag to GitHub.
    * `git push origin master`
    * `git push --tags`
* Upload to RubyGems. In the SDK directory:
    * `gem update --system`
    * `gem build splunk-ruby-sdk.gemspec`
    * `gem push splunk-ruby-sdk-0.1.gem`
    * It will ask you for login info, which you can find on the
      internal [ESWiki](http://eswiki.splunk.com/Ruby_SDK_ERD#RubyGems).
* Delete the release branch:
    * `git push origin :release/0.1`
    * `git branch -d release/0.1`
* Later on when there are docs, Verify with Docs team that:
    * Readme is ready. For point releases, the version number needs to be updated at a minimum.
    * Changelog is ready, includes a list of changes for the current version.
    * Dev Portal updates are ready to be pushed. For point releases, the "What's new" page needs to be updated at a minimum.
    * The API Reference (docs.splunk.com/Documentation/SDK) is ready to be published.
    * Hand off to marketing to announce. See next section.

### Announce!

Hurrah, the new release is basically done! You can now announce it on the
following channels:

* Twitter (@splunkdev, maybe @splunk)
* Google Groups (splunkdev)
* Dev Portal (http://dev.splunk.com)
* Dev Blog (http://blogs.splunk.com/dev)
