# Checking a Dragonwell 25 Extended rehearsal build

Before reviewing a candidate, compare the build log with the intended
source revision. A successful build alone does not identify the source.

1. Find the `Using source repository` line and check that it names the
   rehearsal fork.
2. For a branch build, compare the checked-out commit with the branch head
   recorded when the build was submitted. For a tagged build, compare it
   with the commit to which the tag resolves.
3. Check the release notes for the intended documentation change and its
   issue reference. An equivalent patch already present in the previous
   release should not appear as a new feature.

This checklist applies only to rehearsal builds.
