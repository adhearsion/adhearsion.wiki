# Contributing to Adhearsion (DRAFT)

Adhearsion is a project of noteable size, complexity and stability. As such, it has some requirements with regards to contributions. These requirements and best practices are detailed below. These guidelines apply to Adhearsion core, as well as to official plugins and associated projects.

## Copyright assignment

All copyright in the Adhearsion source code, its documentation, logo and promotional materials lies with the Adhearsion Foundation Inc, a Florida non-profit corporation setup to service the Adhearsion project. Contributions to the Adhearsion project will only be accepted from people or entities with whom the Adhearsion Foundation has an active agreement for the transfer of copyright in such contributions. This is done to ensure the independence and long-term future of the project.

Anyone wishing to contribute code to the project must first submit a signed Contributor Agreement.

TODO: Further details.

## Source control

Adhearsion lives in a Git repository [hosted on Github](http://github.com/adhearsion/adhearsion). This is the official and authorative version of the source code. The repository is managed using a specific workflow based on [git-flow](http://nvie.com/posts/a-successful-git-branching-model/) with the following additions:

### Individual commits

* Should make one type of change at a time. Whitespace fixes should not be bundled in with a bug fix. If you are using "and" or a list in your commit message, you are probably breaking this rule and should split the commit into logical chunks.
* Should have a logically structured commit message: http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
* As an extension of the preceding guidelines on commit messages, the subject line of the commit message should be preceded by a categorisation of the commit contents from the following options:
  * [FEATURE] - additional functionality that did not previously exist
  * [BUGFIX] - changes which address a bug, with the intention of resolving it
  * [UPDATE] - used wherever dependency versions are updated, or internal code which consumes those dependencies is updated to match new APIs.
  * [DOC] - changes which update existing documentation or add new documentation. These may be either ad-hoc or related to code changes.
  * [OTHER] - changes which do not fall into any other category. This covers whitespace, syntax and style changes
* In addition to categorisation, the following tags should be added where appropriate and should immediately follow the categorisation, separated by spaces:
  * [APICHANGE] - to be used if any backward incompatability is introduced by this commit. This should be noted for external APIs only. Internal API changes should have the consumer code updated to match in the same commit.
  * [MINOR] - changes which are not worthy of mention in the CHANGELOG, such as whitespace, syntax or style fixes. These changes should not materially impact the result of executing the code.
* Whenever possible, provide references in commit messages to:
  * Tickets - github issues, use "[closes ]#271" where 'closes' is optional and '#271' references the issue number
  * Mailing list discussions - provide a URL for the appropriate Google Groups page

### Patch submissions

* Always prepare patch submissions on an appropriately named branch, following the git-flow conventions.
* Ensure that patch submissions address only one issue, or one closely related set of issues. This ensures that unrelated patches are not unnecessarily delayed by being grouped together with a patch that cannot be merged right away.
* Choose an appropriate merge target. If the patch is a feature or otherwise applies to the current line of development (highest version number), specify 'develop'. If the patch applies to a maintained release of Adhearsion (for example the 1.x.x series), specify the relevant 'support/*' branch.
* All patches should follow the [[style guide|Code-style-guide]]

#### Testing

* New features which do not have sufficient test coverage will not be accepted.
* Bug fixes should come with a test to demonstrate the issue. This should be committed first, such that it can be shown to fail, with the resolution committed separately in order to make the test pass.

## Filing bugs

* If you encounter an issue with an Adhearsion application, and you are not certain it is a bug in Adhearsion or in your use of the framework, you should first discuss the problem on the [mailing list](http://groups.google.com/group/adhearsion). If it is then identified to be a fault with Adhearsion, you will be directed to file a bug report.
* Bug reports should be filed on the [Github issue tracker](https://github.com/adhearsion/adhearsion/issues). Bug reports should contain the following things:
  * A sensible subject that helps quickly identify the issue.
  * Full steps to reproduce the issue.
  * Full log output at debug level. Feel free to point out specific log lines which you believe may be relevant, but please provide as much context as possible.
  * Full references for version numbers (of Adhearsion, dependencies, Ruby, etc), environment (including OS, environment settings, mode of deployment, etc).
  * Where possible, a minimal test case.
* Some more guidelines on filing good bug reports:
  * http://www.chiark.greenend.org.uk/~sgtatham/bugs.html
  * http://itscommonsensestupid.blogspot.com/2008/07/tips-to-write-good-bug-report.html
  * http://timheuer.com/blog/archive/2011/10/12/anatomy-of-a-good-bug-report.aspx
