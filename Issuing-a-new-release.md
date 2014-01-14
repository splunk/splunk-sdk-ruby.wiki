# Splunk Master SDK Release Instructions

These are instructions on the various steps necessary to put out a new
release of a Splunk SDK. Even though the instructions are public,
these steps are only meant to be taken by the SDK maintainers. They are meant
to be executed by the technical writer and developer together.

0. Create a release branch off of `develop`. This avoids problems if anyone else is merging code into `develop` while you are trying to release.
    * `git checkout develop`
    * `git branch release/1.0.3`
    * `git checkout release/1.0.3`
1. Search for the previous version number in the SDK. If it appears anywhere but in the list in the next step, refactor that occurrence so it refers to one of those three.
2. Update the version number in the places it appears in the SDK:
    * `lib/splunk-sdk-ruby/version.rb`
    * `README.md`
    * `splunk-sdk-ruby.gemspec`
3. Remove old temporary branches. This includes feature branches, old release branches, and most branches that have been merged to develop.
4. Update the changelog.
    * Add a header `## Version 1.0.3` to the top
    * Add subsections for breaking changes, new features, and bugs fixed.
5. Check that `README.md` is up to date.
6. Run all the examples.
7. Run all the dev.splunk.com code samples.
8. Commit all changes you have made in this process to the `release/1.0.3` branch.
9. Run the test matrix in continuous integration on the `release/1.0.3` branch. Fix anything that broke and rerun until it all passes.
10. Run the `release.rb` script in the root of the SDK repository. You may need to pass it the RubyGems username and password via the `--username` and `--password` options. (Our Splunk username and password for RubyGems are on [ESWiki](http://eswiki.splunk.com/Ruby_SDK_ERD#RubyGems)).
18. Send the hashes and the zip file to the technical writer to post.
19. Push all doc updates to the web.
20. Queue the MD5 sum and zip file to be posted.
21. Sign off on release and hand off to marketing to announce. Send email to `scrum-devplat` alias.

### Announce!

Hurrah, the new release is basically done! You can now announce it on the
following channels:

* Twitter (@splunkdev, maybe @splunk)
* Google Groups (splunkdev)
* Dev Portal (http://dev.splunk.com)
* Dev Blog (http://blogs.splunk.com/dev)