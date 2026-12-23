# Hugo build and release check

Build to a fresh directory with `hugo --panicOnWarning --destination "$build_dir"`. Preserve Hugo’s exit status. Save the build output locally if you only return a short result. Inspect the specific generated route and expected text or link, for example with `rg -F -q -- "$expected" "$build_dir/index.html"`. Check that the file exists first so a missing route and missing content are distinct.

For a release, record the commit, the observed local build and push results, and the URL. Verify the expected change at the live URL separately. A short handoff for a push awaiting deployment can say “Commit `<sha>` was accepted by the remote. Live verification is pending. Fetch `<url>` and check for `<expected text or link>`.” Resume by running that check. A successful response alone only establishes reachability.
