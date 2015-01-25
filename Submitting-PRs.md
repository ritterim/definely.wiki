When submitting a PR (either bug fix or feature-implementation), please remember these bullet-points:
  - the PR should come from your fork (i.e. not from the ritterim/definely repo.)
  - base your work off the `development` branch. *Make sure to rebase your feature-branch prior to finalizing the PR*.
  - Tests are **strongly** encouraged – even if it's a minor change. We use [mocha](http://mochajs.org/) and run both TDD and BDD-style tests. The former should have a filename ending with `Tests` while the latter uses a `Spec`-convention. The test-file should be within the same directory as the [SUT](http://en.wikipedia.org/wiki/System_under_test). The optionality of tests is at the sole-discretion of repo. owner(s) reviewing the PR.
  - Proper commit messages are a **must**. You don't need to write a chapter – just make sure it properly describes the changeset. On the other hand, being more descriptive is always a :+1:.
  - When filling the description-field on your PR, feel free to include before/after images to assist describing your fix/feature.
  - We use four-spaces per indentation. Here's some extracurricular reading in case you like the "space v tab" debate:
    - [Stack Exchange](http://programmers.stackexchange.com/questions/57/tabs-versus-spaces-what-is-the-proper-indentation-character-for-everything-in-e)
    - [Tabs Versus Spaces](http://c2.com/cgi/wiki?TabsVersusSpaces)
    - [Tabs versus Spaces](http://www.jwz.org/doc/tabs-vs-spaces.html)