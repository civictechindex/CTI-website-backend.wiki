These requirements are still been discussed.

We can divide the requirements in MVP and Post-MVP or other priority approach.

### Landing Page
* This is temporary until the site is live
* A user can enter their email and send it to the API/subscribe endpoint 
* Page comes back with success or error message (including "wrong format" and "already subscribed")
* The "want to join the CTI" button goes to https://www.hackforla.org/projects/civic-tech-index
* Social media icons go to the "social media" page

### Home Page
* <b>Learn Mode</b> goes to the "About" page
* <b>See how the civic tech index is used by:</b>
* For MVP, the list of organization logos is built only in UI, they are the most significant (by which criteria?) organizations in CTI (?). Clicking will go to the organization projects page (the [Contributor](#contributors))
* <b>View More Contributors"</b> goes to Contributors
* <b>Trending Topics</b>
For MVP, the list is manually created in the UI. 
Post MVP, we'll need an API to return the items (the most popular searches [or topics?])

### About
* Shows a video with an overview of CTI tools
* <b>Tag Your Project</b> goes to Tag Generator

<a name=contributors></a>
### Contributors / Organizations / Directory
* On landing, the UI calls the "organizations" API which returns all the Organizations in three (parent/children) and sorted alphabetically

* The user should be able to add an Organization. Button goes to an FAQ that explains how to add an Organization (call API organizations/{id}. Ideally (post MVP), store in DB with a "review" flag and create a CTI Github issue for CTI team to review and approve (MVP is a Google form). Until the Organization is stored/approved users won't find the projects (even if cti tagged via Contributor page, but the user will find the projects via "Search Projects"

* The user or the system should associates some tags to the organization like "civictechindex", "codeforall", "codeforafrica" and "codefortanzania" for example
* These tags should be returned when a user is adding a project/repository. I think now the organization tags are "generated" every time (probably GH has topic-tags only on repository, not organization)
* It would be nice to show how many projects (and in which status) the Organization has
* The user should be able to search organizations on many criteria (no need to qualify the criteria) like location or purpose (for example, Jersey or Food or both)
* From the list of organizations returned by the search (or scrolling through the initial list) the user can click on a specific organization
* Clicking on an organization should go to the link provided by the organization. and it shows the civictech projects (summary?) belonging to this organization sort by ...
* A project can belong to more than one organization

Organization table should have a field for topic_tag (the open-okland vs openokland, the value that the organization uses in its github repository)

and below, github search all repositories that have the topic_tag (openokland) 

On page load, query all repositories using the topic_tag that matches the organization_name (openokland, from our DB)

List below will have also some of the same projects of list above. List above are repositories tagged openokalnd but in giosce's github.

<a name=tag-generator></a>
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
1. Upon landing on this page, the user sees the 5 most common answers (and their questions).
2. The user can search in the FAQs in the database (how does the DB search works if the user submit more than one word?). Should we have typeahead? (post MVP maybe)
When the user expands/click on one of the FAQ returned, the API increment_counter is called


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
