# Splunk Ruby SDK Release Instructions

These are instructions on the various steps necessary to put out a new
release of the Splunk Ruby SDK. Even though the instructions are public,
these steps are only meant to be taken by the SDK maintainers.

### Dev phase 1:

0. Create release branch off of develop (`release/1.0`)
1. Update the version number in `lib/splunk-sdk-ruby/version.rb`, `README.md`, and `splunk-sdk-ruby.gemspec`. Search for 0.8 in the whole SDK and fix any out of date version numbers.
2. Remove old temporary branches. This includes feature branches, old release branches, and most branches that have been merged to develop.
3. Update changelog.
4. Run all examples.
5. Run all dev.splunk.com code samples.
6. Run test suite on full test matrix.
7. Sign off on phase1 and hand off to technical writer.

### Docs phase:

1. Edit the developer's changelog updates.
2. Check that the readme is ready.
3. Dev Portal updates are ready to be pushed. For point releases, the "What's new" page needs to be updated at a minimum.
4. The API Reference (docs.splunk.com/Documentation/SDK) is ready to be published.
5. Sign off on docs and hand back to developer.
6. Generate an MD5 checksum for the final ZIP download.

### Developer phase 2:

1. Make sure the version number change didn't break anything:
    * Install the SDK in a clean VM and in a clean RVM instance of Ruby and clean gemset.
    * Run test suite.
    * Run the SDK examples.
2. Merge to `master` locally. Ensure the commit message is "Release 1.0".
    * `git checkout master`
    * `git merge --no-ff -m "Release 1.0" release/1.0`
3. Tag the above commit as `1.0`.
    * `git tag 1.0`
4. Push the `master` and the `1.0` tag to GitHub.
    * `git push origin master`
    * `git push --tags`
5. Upload to RubyGems. In the SDK directory:
    * `gem update --system`
    * `gem build splunk-sdk-ruby.gemspec`
    * `gem push splunk-sdk-ruby-1.0.gem`
    * It will ask you for login info, which you can find on the
      internal [ESWiki](http://eswiki.splunk.com/Ruby_SDK_ERD#RubyGems).
6. Delete the release branch:
    * `git push origin :release/1.0`
    * `git branch -d release/1.0`
7. Verify with Docs team that:
    * The ZIP file has been posted.
    * Readme is ready. For point releases, the version number needs to be updated at a minimum.
    * Changelog is ready, includes a list of changes for the current version.
    * Dev Portal updates are ready to be pushed. For point releases, the "What's new" page and download links need to be updated at the very least.
    * The API Reference (docs.splunk.com/Documentation/SDK) is ready to be published.
8. Verify the posted ZIP:
    * Download the ZIP and make sure the checksum matches the original file.
9. Sign off on release and hand off to marketing to announce. See next section.

### Announce!

Hurrah, the new release is basically done! You can now announce it on the
following channels:

* Twitter (@splunkdev, maybe @splunk)
* Google Groups (splunkdev)
* Dev Portal (http://dev.splunk.com)
* Dev Blog (http://blogs.splunk.com/dev)