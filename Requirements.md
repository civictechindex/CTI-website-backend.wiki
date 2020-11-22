These requirements are still been discussed.

We can divide the requirements in MVP and Post-MVP or other priority approach.

### Home Page
<b>See how the civic tech index is used by:</b>
<br>
Are these the x largest (by number of projects) organizations in CTI?

<b>Trending Topics</b>
<br>
Are these the most common topics across CTI projects or the most common terms people search for?

### Organizations / Contributors / Directory
* The user should be able to add an Organization
* The user or the system should associates some tags to the organization like "civictechindex", "codeforall", "codeforafrica" and "codefortanzania" for example
* These tags should be returned when a user is adding a project/repository. I think now the organization tags are "generated" every time (probably GH has topic-tags only on repository, not organization)
* It would be nice to show how many projects (and in which status) the Organization has
* The user should be able to search organizations on many criteria (no need to qualify the criteria) like location or purpose (for example, Jersey or Food or both)
* From the list of organizations returned by the search (or scrolling through the initial list) the user can click on a specific organization
* Clicking on an organization should show more details about the organization and the civictech projects (summary?) belonging to this organization sort by ...
* A project can belong to more than one organization

### Tag Generator
This is the feature by which a github repository admin or contributor can add a repository (project) to the Civic Tech Index (CTI) with standard and custom tags.
In fact, the process to include a repository within the CTI is based on adding CTI standard tags (civictechindex tag will be the topmost criteria to retrieve CTI projects).

The Tag Generator adds automatically the standard tags:
* If the repository belongs to a known organization (and the user enters it) the Tag Generator adds tags like "civictechindex", "codeforall", "codeforafrica" and "codefortanzania" for example
* Otherwise it will add only "civictechindex"

The user can then add additional tags that signify the purpose of the project or its location or other characteristics such as "food-insecurity" or "homeless-outreach".

The standard tags can not be removed. 

The front-end should suggest the tag when a user starts to type a custom tag. The system should present a list of existing tags that match what the user is typing, for example as the user types in food, the system should display food-insecurity, food-pantry, food-bank, collect-food, etc.

The system should encourage the user to reuse an existing tag rather than create a new one.

When the user clicks "Submit" the system saves the tags in (github or database?). Can the user enter anything else?

The user should be able to modify or delete the custom tags later on.

[Technical Design](../wiki/Technical-Design#tag-generator)

<a name=faq></a>
### FAQ
1. Upon landing on this page, the user sees the 5 most common FAQs.
2. The user can search in the FAQs in the database (how does the DB search works if the user submit more than one word?). Should we have typeahead?
3. The system records the FAQ searches and "clicks", it keeps a counter of the terms searched and the FAQs clicked. This will assign a "popularity" weigh to the FAQs.
> How is this counting feature different whether the user types "add a project" versus clicks "how to add a project to CTI"? In this case I guess the system should return "how to add a project to CTI" when the user searches "add a project" and the counter should go up for "how to add a project to CTI" instead of recording "add a project" FAQ search.

4. If no answer can be found in the database, the user can "submit" his/her question (is that what the button "Contact us" does?). The question will be saved in the database, the user will receive a message saying to check back in a few days.
5. The CTI administrator will be able to see all the unanswered questions and type in an answer (which could refer to another FAQ).

### Search Projects

Search in Github or our database?

1. In the search box the user can type anything they want to search by. From location, to spoken language, from programming language to area of concern or issue.
2. The system will return the list of projects that match at least one search keyword. The search keywords are interpreted in OR (as opposed to AND). The list of projects should be sorted by ...
3. The user can further refine the result by programming language, affiliation (organization), number of open issues, last update timespan, location.
> The list of checkboxes to check (to refine the result) doesn't depend on the list of retrieved projects (it's kind of static). <br>
> The refining of the result is performed in the front-end (or back-end?)

4. Clicking on the project URL (or icon or square) should open the project git repository page.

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
* <b>How to do it:</b> I don't see a screenshot
* <b>Donate:</b> Back-end link to a donations platform? Link to CfA donations page?
* <b>Share CTI:</b> Does it need a page? Or just the social media icons? How does it (back-end) work when clicking on an icon?
<br> It is a page with various widgets to post about CTI
* <b>Volunteer with us:</b> Link to a form, which fields in the form, where does the form go? Plus link to a project team page (not github?)
* <b>FAQ:</b> <a href=#faq>faq</a>
