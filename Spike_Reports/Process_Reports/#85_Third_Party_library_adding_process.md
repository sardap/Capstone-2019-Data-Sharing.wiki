# Spike #85 - Process for adding third-party libraries

>*Shane Vincent - 09/04/2019*

## Goals / Deliverables

A guide to adding third-party libraries to our project. It will include the processes of checking the library, checking whether it's compatible with our project and adding a reference to it in a dedicated document.

## Technologies, Tools and Resources Used

* [Best practices](https://www.mobgen.com/best-practices-adding-external-dependency/)
* [Evaluating third-party libraries](https://medium.com/bpxl-craft/evaluating-third-party-libraries-81dce02aa465)

## What we found out

Describe what you discovered relating to the outcomes of the spike.  Use screenshots, graphs, code examples etc.  For code examples avoid screenshots and use the code tags.

### Checking the library

Figure out if the library is a good fit: 
* Does it do what we need it to do? 
* How much time will be spent customizing it to satisfy our requirements?
* Do we plan on extending this in the future? If so, will the library allow room for expansion?

Evaluate whether the library is worthwhile. Have a look around where you have found the library and try to find out:
* How many people are using it? Generally the community can shed light on whether it's being well maintained and of good quality.
* How long has the library been around for? Mature libraries are usually better than new ones, but might not still be active.
* Does the library have an active maintainer? If so, do they engage with the community?
* Does a Google search or StackOverflow search yield positive comments and questions with definite answers, or does the community seem to be struggling with this library's implementation?

Perform a quick code evaluation. If the library requires a lot of manual work before it can function correctly, then it could be more trouble than worth:
* Is the code base made up of large, bloated components? Smaller components could help by easily accomodating only using part of the library.
* If the project needs to stop using this library in the future, how much code would need to be discarded?
* Does this framework rely on undocumented or quickly changing system framework APIs?
* How will this library be affected by OS updates?
* Are error messages and conditions well documented?
* How difficult is it to setup your dev environment for the first time?

### Licensing

Only some licenses will work with our project. Check the [license page on the wiki](https://github.com/sardap/Capstone-2019-Data-Sharing/wiki/%2385_spike_acceptable_licenses) for compatible licenses.
If you end up adding this library to the project then you must also add the license of the third-party library to the [wiki page for used licences](https://github.com/sardap/Capstone-2019-Data-Sharing/wiki/Third_party_libraries_used)

### Adding it to the wiki

Add details about the third-party library to the wiki, including where it was found and briefly explain where it fits in the project.
