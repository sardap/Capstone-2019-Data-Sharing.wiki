# Spike #51 - Github plugins and functionality

>*Nhi Van Nguyen - 22/03/2019*

## Goals / Deliverables

Find Github apps or functionality that support the team work process and code quality. We are looking to solve two problems:

* Pull requests are made but should not be in "Needs Review"
* Check for spelling mistakes in code and pull requests

## Technologies, Tools and Resources Used

* Github marketplace
* Github documentation and news article

## What we found out

### Pull requests that are not ready for review

* Users can create Draft pull request on Github. These draft pull requests will be marked as unfit for review until the author said otherwise. However, this functionality is only available for public repostiories for a single user and all type of reporitories for Github Team which requires subscription fees.
* Github plugin WIP is available for "draft pull requests" on single user's private repository. There is a free subscription for this app with basic checks for WIP tags in the title of a pull request. Here the link to the app on Github Marketplace - [click me](https://github.com/marketplace/wip)

### Spell check in changes

* While there is no app avaiable on Marketplace that performs spell check in the changes in pull requests, there are other non-Marketplace scripts and apps that do check for spelling mistakes and fixes them.
  * Here is **an pre-commit script** that spell-checks the content of what is about to be committed. ([Click me](https://github.com/mprpic/git-spell-check))
  * Here is **a CLI tool** that do spell check in repositories and automatically create pull requests to fix any spelling erros that are found. ([Click me](https://github.com/tbroadley/github-spellcheck-cli)) 
