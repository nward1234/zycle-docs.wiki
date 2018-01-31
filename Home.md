Welcome to the zycle-docs wiki!

* [Plans for the first Zycle Hackfest](https://github.com/nward1234/zycle-docs/wiki/Plans-for-the-first-Zycle-Hackfest)

* We use Github Issues, Milestones and Boards in this git repo to manage our work for the Zycle work. See the *Issues* tab above and also watch the short [Professional Guides: Managing Projects video](https://www.youtube.com/watch?v=nI5VdsVl0FM). 

* If we decide that we want a documentation site with a workflow for ensure the quality of the documentation, then we could use Python Sphinx with readthedocs.org or we could setup our own documentation CI/CD process on AWS rather than using readthedocs.org. Sphinx is a wiki managed as a git repo and the git repo can be setup to require pull requests for changes. When a change is accepted, it can automatically be published on readthedocs.org. We have a sample currently at http://zycle-docs.readthedocs.io/en/latest/. For people to contribute to the documentation, they fork the master branch of this repo (i.e. the *zycle-docs* repo), make their changes, and submit a pull request. When changes are committed to the master branch, readthedocs.org will build the website using Python Sphinx and publish it. Content on the site is managed as wiki files using reStructure wiki syntax and/or Markdown syntax. reStructure is similar to the more widely known Markdown syntax, but has additional syntax to provide better capabilities for managing technical documentation. 

