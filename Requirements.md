These requirements are still been discussed.

We can divide the requirements in MVP and Post-MVP or other priority approach.

### Organizations / Contributors / Directory
* The user should be able to add an Organization
* The user or the system should associates some tags to the organization like "civictechindex", "codeforall", "codeforafrica" and "codefortanzania" for example
* These tags should be returned when a user is adding a project/repository. I think now the organization tags are "generated" every time (probably GH has topic-tags only on repository, not organization)
* It would be nice to show how many projects (and in which status) the Organization has
* The user should be able to search organizations on many criteria (no need to qualify the criteria) like location or purpose (for example, Jersey or Food or both)
* From the list of organizations returned by the search (or scrolling through the initial list) the user can click on a specific organization
* Clicking on an organization should show more details about the organization and the civictech projects belonging to this organization
* A project can belong to more than one organization

### Tag Generator
This is the feature by which a github repository admin or contributor can add a repository (project) to the Civic Tech Index (CTI) with custom or standard tags.
In fact, the process to include a repository within the CTI is based on adding CTI standard tags.

The Tag Generator adds automatically the standard tags:
* If the repository belongs to a known organization (and the user enters it) the Tag Generator adds tags like "civictechindex", "codeforall", "codeforafrica" and "codefortanzania" for example
* Otherwise it will add only "civictechindex"

The user can then add additional tags that signify the purpose of the project or its location or other characteristics such as "food-insecurity" or "homeless-outreach".

The standard tags can not be removed. 

The front-end should suggest the tag when a user starts to type a custom tag. The system should present a list of existing tags that match what the user is typing, for example as the user types in food, the system should display food-insecurity, food-pantry, food-bank, collect-food, etc.

The system should encourage the user to reuse an existing tag rather than create a new one.

When the user clicks "Submit" the system saves the tags in (github or database?)

The user should be able to modify or delete the custom tags later on.

[Technical Design](../wiki/Technical-Design#tag-generator)

### FAQ
Upon landing on this page, the user sees the 5 most common FAQs.
<br>
The user can search in the FAQs in the database (how does the DB search works if the user submit more than one word?). Should we have return-while-typing?
<br>
The system records the FAQ searches and "clicks", it keeps a counter of the term searched and the FAQs clicked. This will assign a "popularity" weigh to the FAQs.
<br>
How is this counting feature different whether the user types "add a project" versus clicks "how to add a project to CTI"? In this case I guess the system should return "how to add a project to CTI" when the user searches "add a project" and counter should go up for "how to add a project to CTI" instead of recording "add a project" FAQ search.

If no answer can be found in the database, the user can "submit" his/her question (is that what the button "Contact us" does?). The question will be saved in the database, the user will receive a message saying to check back in a few days.
The CTI administrator will be able to see all the unanswered questions and type in an answer (which could refer to another FAQ).

### Search (Projects?)

Search in Github or our database?
In the search box the user can type anything they want to search by. From location, to spoken language, from programming language to area of concern or issue.

The system will return the list of projects that match at least on search keyword. The search keywords are interpreted in OR (as opposed to AND). The list of project should be sorted by ...

The user can further refine the result by programming language, affiliation (organization), number of open issues, last update timespan, location.
<br>
The list of checkboxes to check (to refine the result) doesn't depend on the list of retrieved projects (it's kind of static).
<br>
The refining of the result is performed in the front-end (or back-end?)

Clicking on the project URL (or icon or square) should open the project git repository page.

Github has various API like
<br>
https://api.github.com/search/repositories?q=tetris+language:assembly&sort=stars&order=desc
<br>
https://api.github.com/search/repositories?q=topic:ruby+topic:rails 
<br>
https://api.github.com/search/labels?repository_id=64778136&q=bug+defect+enhancement

More sophisticated Github queries are available

### Radical Collaboration (Support Us?)
This is a set of pages
* #### How to do it - I don't see a screenshot
* #### Donate - back-end link to a donations platform? "Simply" link to CfA donations page?
* #### Share CTI - Does it need a page? Or just the social media icons? How does it (back-end) work when clicking on an icon?
<br> It is a page with various widgets to post about CTI
* #### Volunteer with us - Is it more than providing email? Where does it go? Link to a form? Which fields in the form? Save in database? What we'll do with people that send the form?
* #### FAQ
