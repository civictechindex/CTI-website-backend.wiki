Welcome to the CTI-website-backend wiki!

This Wiki describes the project requirements, design, technical architecture, integration and build, testing, deployment and runtime architecture.

***

[Screenshots - Wireframes (FIGMA)](https://www.figma.com/file/EFoSuj1b9G4aZ7bN8OX8tf/CivicTechIndex---Master-Design-File---3.8.20?node-id=3227%3A17164)

[API Swagger](https://test-civictechindexadmin.herokuapp.com/swagger/)

[Database Diagram And Description](https://drive.google.com/file/d/1nFra7PsgAiN56HO6IwJgYqUH1SaXIUr5/view)

***
### Inventory

<table>
<tr><th>#</th><th>Page/Feature</th><th>Notes</th><th>Back-End</th><th>API endpoint</th></tr>
<tr><td>1</td><td>Landing</td><td></td><td>Collect user email?</td><td></td></tr>
<tr><td>2</td><td>Home</td><td></td><td>Retrieve top organizations and topics?</td><td></td></tr>
<tr><td>3</td><td>About</td><td></td><td>None?</td><td></td></tr>
<tr>
<td>4</td><td>FAQ</td><td></td><td>Retrieve FAQs, search FAQs, submit FAQ?</td>
<td>GET api/faqs<br>GET api/faqs/$id<br>PATCH api/faqs/$id<br>PUT api/faqs/$question</td>
</tr>
<tr>
<td>5</td><td>Index Contributor Landing</td><td>Organizations?</td><td>Retrieve Organizations</td>
<td>GET api/organizations</td>
</tr>
<tr>
<td>6</td><td>Index Contributor Detail</td><td>Organization?</td><td>Retrieve an Organization with its projects?</td>
<td>GET api/organizations/$id</td>
</tr>
<tr>
<td>7</td><td>Search</td><td>Projects, Organizations too?</td><td></td><td></td></tr>
<tr>
<td>8</td><td>Tag Generator</td><td>This feature is various pages</td><td>Retrieve tags, add tags, delete tags?</td><td></td></tr>
</table>

***

[Requirements](https://github.com/civictechindex/CTI-website-backend/wiki/Requirements)

***

[Technical Design](https://github.com/civictechindex/CTI-website-backend/wiki/Technical-Design)

***

[Testing](https://github.com/civictechindex/CTI-website-backend/wiki/Testing)

***

[Deployment](https://github.com/civictechindex/CTI-website-backend/wiki/Deployment)

