# Splunk Master SDK Release Instructions

These are instructions on the various steps necessary to put out a new
release of a Splunk SDK. Even though the instructions are public,
these steps are only meant to be taken by the SDK maintainers.

These instructions assume that you are beginning with a commit of an SDK
which passes all tests on all tier 1 configurations. They are meant to
be executed by the technical writer and developer together.

0. Create `release` branch off of `develop` (`release/`*version*)
1. Update the version number everywhere it is known to appear in the SDK.
    * **Ruby**: in `lib/splunk-sdk-ruby/version.rb`, `README.md`, and `splunk-sdk-ruby.gemspec`.
2. Search for the previous version number in the SDK and correct it anywhere it is found. Add those places to the list above.
2. Remove old temporary branches. This includes feature branches, old release branches, and most branches that have been merged to develop.
3. Update the changelog.
    * Add a header `## Version `*version* to the top
    * Add subsections for breaking changes, new features, and bugs fixed.
3. Check that `README.md` is up to date.
4. Run all the examples.
5. Run all the dev.splunk.com code samples.
6. Commit all changes you have made in this process to the `release/`*version* branch.
7. Prepare all Dev Portal updates to be pushed. At a minimum the "What's new" page needs to be updated.
8. Ensure that the API Reference (docs.splunk.com/Documentation/SDK) is ready to be published.
9. Make sure the version number change didn't break anything:
    * **Ruby**: install the SDK in a clean VM and in a clean RVM instance of Ruby and clean gemset, run the test suite and the SDK examples.
10. Merge to `master` locally. Ensure the commit message is "Release *version*".
    * `git checkout master`
    * `git merge --no-ff -m "Release `*version*`" release/`*version*
11. Tag the above commit as *version*.
    * `git tag` *version*
12. Push the `master` branch and the *version* tag to GitHub.
    * `git push origin master`
    * `git push --tags`
13. Upload to the relevant package manager.
    * **Ruby**: Upload to RubyGems. In the SDK directory:
       * `gem update --system`
       * `gem build splunk-sdk-ruby.gemspec`
       * `gem push splunk-sdk-ruby-1.0.gem`
       * It will ask you for login info, which you can find on the
         internal [ESWiki](http://eswiki.splunk.com/Ruby_SDK_ERD#RubyGems).
14. Check that the package uploaded to the package manager works.
    * **Ruby**: In a clean VM, run `gem install splunk-sdk-ruby` to install the package, then in `irb`, run `require "splunk-sdk-ruby"`.
15. Delete the release branch:
    * `git push origin :release/`*version*
    * `git branch -d release/`*version*
16. Download a zip file of the repository from github. Rename it to splunk-sdk-*language*-*version*.zip.
17. (Docs) Calculate MD5 & SHA-512 sums of the *final* zip file.
18. (Web team) Queue the MD5 sum and zip file to be posted.
19. Sign off on release and hand off to marketing to announce. Send email to `scrum-devplat` alias.

### Announce!

Hurrah, the new release is basically done! You can now announce it on the
following channels:

* Twitter (@splunkdev, maybe @splunk)
* Google Groups (splunkdev)
* Dev Portal (http://dev.splunk.com)
* Dev Blog (http://blogs.splunk.com/dev)