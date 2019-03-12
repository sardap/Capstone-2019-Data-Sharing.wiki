# Making a wiki page

Wiki pages must be created for project-wide documentation for the following topics.
* Spike Reports
* Guides
* Code Documentation
* Architecture pages

## Non-specific instructions
1. Clone the wiki repo.
``` 
https://github.com/sardap/Capstone-2019-Data-Sharing.wiki.git 
``` 
2. Create a branch Example:
``` 
git checkout -b "Making_an_wiki_page"
``` 
3. Create the file (I'm not telling you how). However, filenames should be in lowercase-dashed.

4. Write your page can use the following formats
* Markdown
* Creole
* AsciiDoc
* MediaWiki
* Org-mode
* Pod
* RDoc
* Textile
* reStructuredText
But please use Markdown where possible because of ease of editing.

5. Refer to the below section and find any topic specific pages.

6. Switch to the master branch
``` 
git checkout master
``` 

7. Merge your new page(s) into the wiki.
``` 
git merge YOUR_WIKI_PAGE_BRANCH
``` 

## For Spike Report
[Refer here](https://github.com/sardap/Capstone-2019-Data-Sharing/wiki/spike-report-template)

## Guides
Please make them clear and be willing to update if someone cannot understand the guide.

## Code Documentation
TBD

## Architecture pages
TBD