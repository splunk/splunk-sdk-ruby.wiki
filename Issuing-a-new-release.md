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
10. Run the following `bash` script:

    # Merge the release to the master branch.
    git checkout master
    git merge --no-ff -m "Release 1.0.3" release/1.0.3
    # Tag the commit as 1.0.3
    git tag 1.0.3
    # Push everything to GitHub
    git push origin master
    git push --tags
    # Push to RubyGems
    gem update --system
    gem build splunk-sdk-ruby.gemspec
    # Replace username and password with credentials from
    #   http://eswiki.splunk.com/Ruby_SDK_ERD#RubyGems
    echo -e 'username\npassword' | gem push splunk-sdk-ruby-1.0.3.gem
    # Verify that the push worked.
    pushd ~
    rvm gemset create 1.0.3-test-gemset
    rvm gemset use 1.0.3-test-gemset
    gem install rake test-unit nokogiri splunk-sdk-ruby
    if [ '1.0.3' = `ruby -e "require 'splunk-sdk-ruby'; puts Splunk::VERSION + \"\n\""` ]; then
        # The push worked. Clean up.
        yes | rvm gemset delete 1.0.3-test-gemset
        popd
        git push origin :release/1.0.3
        git branch -d release/1.0.3
        # Back merge the release work to develop
        git checkout develop
        git merge master
        git checkout master
        cd ..
        curl https://github.com/splunk/splunk-sdk-ruby/archive/master.zip -o splunk-sdk-ruby-1.0.3.zip
        md5sum splunk-sdk-ruby-1.0.3.zip > splunk-sdk-ruby-1.0.3.zip.hashes
        sha512sum splunk-sdk-ruby-1.0.3.zip >> splunk-sdk-ruby-1.0.3.zip.hashes
    else
        popd
        echo 'Ruby 1.0.3 did not install from RubyGems! Something has gone wrong!'
    fi
     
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