*The Big Picture*

The over-arching goal of the End-to-End-Provenance project is to
facilitate the collection and use of data provenance in
science. Supporting this larger goal there are many smaller goals and
inter-related projects with various life-spans (months, years decades)
and will be developed by many people. Communication, documentation and
versioning help to create well crafted, long-lasting software.

*Tools*

- Git, a version control system originally developed to help write
  Linux, tracks the differences in software files as they are written.
- Github provides a centralized server and web interface toolbox to
  help coders collaborate.
- ant is a tool that uses specially formatted xml files and is commonly 
  used to build software or testing or other Unix-style scripts


*Organizing*

- Each new project will be assigned a team, which allows for multiple
  repositories to be created associated with a given project.
- A lead will be assigned to each team who will be tasked with laying
  out Milestones, populating and assigning issues and checking in on
  progress.
- Each repository should have a branch structure as follows:
 - **Master**: stable version that is recommended for users outside of
   the research team
 - **Beta**: functional branch that serves as a place for merging
   development branches prior to merger with **Master**.  Code in this
   branch should be stable enough to be used by other members of
   the research team,
 - *development branches*: can be named for a person or a task
- This structure allows each team member to work on projects on their
  own machines or servers and then share them in an organized way that
  will allow others to quickly access the independent contributions of
  the whole team and helping people from stepping on each other's
  toes!
- Check and make sure that git is installed on your computer. Github's
  web interface is great and is recommended as the main way to
  interact with Github. There is a desktop interface as well.

*Basic Workflow*

0. Start a new or clone an existing repository.  You only need to do
   this once per repository.

To make changes to a repository:

1. Take a look at the issues and milestone (aka. project goals) and
   either get assigned to an issue or create a new one. 

2. Create and/or switch to the right branch you want to work on.

3. Do your work. This is completely independent of git and you will
   need to save changes you've made to your files in your repository. 
   You should be committing these changes frequently in your branch, 
   for example, for each incremental step that works.

4. If you are changing RDataTracker and you have added a new feature 
   that does not have an existing test case, you should add a test case
   to the regression test suite.

  RDataTracker has extensive regression tests.  You will need to have
  ant installed to run them.  The ant script to run the tests is
  called test-no-instrumentation.xml.  There are detailed
  instructions on how to run the tests and how to add new tests at the
  top of that file.

When you believe that the code is ready to be shared with the rest of
the team:

5. If working on RDataTracker, run the regression tests.  **Be sure to 
   install your version of RDataTracker so that R finds it when loaded
   as a library.**  The easiest way to do this is by running "ant install".
  
   If the regression tests do not work, fix your code.  **Do not proceed 
   past this point until the regression tests pass.**

6. Have another developer review your code.  If they identify problems,
   fix them and run the regression tests again (no matter how small the
   change) and review again.  **Do not proceed past this point until both
   the regression tests pass and the reviewer approves.**

7. After regression tests pass and the reviewer approves, you should
   merge your code into beta: 
   - Switch to the beta branch.
   - Pull changes to the beta branch
   - Merge your code into beta
   - Run the regression tests again.  If they pass, commit & push your
     changes.  If they do not pass and the problems are in your code,
     create a branch to fix the problems, repeating the earlier steps.
     If there are problems that are caused by somebody else's changes,
     hmmm... 
 
8. Once you've finished working on your issue, close it and celebrate!

*Merging beta into master*
- Each project will have a single designated person who can merge
  changes into master.  They are:

- RDataTracker - Emery
- DDG Explorer - Barb
- Provenance Map Orbiter - 
- Core Provenance Library -

*Open questions*
- When should we push to master?
- When do we update version numbers?  How are version numbers structured?

Check out the following guide to learn how to do all of this in more detail: https://guides.github.com

For quick reference, check out this cheat sheet: http://byte.kde.org/~zrusin/git/git-cheat-sheet-large.png

Also read this to learn more about writing good commits: http://chris.beams.io/posts/git-commit/