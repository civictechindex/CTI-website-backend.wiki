Welcome to the CTI-website-backend wiki!

This Wiki will describe the project requirements, design, technical architecture, integration and build, testing, deployment and runtime architecture.

https://www.figma.com/file/EFoSuj1b9G4aZ7bN8OX8tf/CivicTechIndex---Master-Design-File---3.8.20?node-id=3227%3A17164

https://test-civictechindexadmin.herokuapp.com/swagger/

[Testing And Deployment](https://github.com/civictechindex/CTI-website-backend/wiki/Testing-And-Deployment)

## Requirements

### Organizations
* The user should be able to add an Organization.
* The user or the system should associate some tags to the organization like "civictechindex", "codeforall", "codeforafrica" and "codefortanzania" for example.
* These tags should be returned when a user is adding a project/repository. I think now the organization tags are "generated" every time (probably GH has topic-tags only on repository, not organization).

### Tag Generator
This is the feature by which a repository admin or contributor can add a repository (project) to the Civic Tech Index (CTI) with custom or standard tags.
In fact, the process to include a repository within the CTI is based on adding CTI standard tags.

The Tag Generator adds automatically the standard tags:
* If the repository belongs to a known organization (and the user enters it) the Tag Generator adds tags like "civictechindex", "codeforall", "codeforafrica" and "codefortanzania" for example
* Otherwise it will add only "civictechindex"

The user can then add additional tags that signify the purpose of the project or its location or other characteristics such as "food-insecurity" or "homeless-outreach".

The standard tags can not be removed. 

The front-end should suggest the tag when user start to type a custom tags, the system should present a list of existing tags that match what the user is typing.


