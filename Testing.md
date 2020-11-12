It would be great if we can have at least 2 online environments, one for testing/UAT (and another for production).
<br>
It seems that the staging location should be https://cti-dev.herokuapp.com/

This page will also explain and provide link to unit test suites (Cypress for UI, Postman for API?) and the results of running them within the CI/CD pipeline.

***

### Tag Generator
I think I'm seeing a some problems in the tag generator page http://civictechindex.org/tag-generator 
* Once I select an organization and found a project the page shows "These are your repository’s current topic tags:" but, if there are no tags, it would be better to display "There are currently not tags in your repository." 
* Then it shows civictechindex and code-for-newark tags (and the instructions to add them in GH) but no possibility to add more tags. 
* Also, I can say I'm not affiliated with an organization, paste the same GH url, the project is found and now it shows me only the civictechindex tag (and another checkbox). 
* If Organization name is strange (spaces, parenthesis, different alphabet) the tags are strange too (wonder if GH will accept them).
* Also, a user can enter Code for Tucson and then paste repository Code4Newark/newark-viz and the system doesn't alert of any discrepancy.
* How are organizations sorted in the dropdown?

### Contributors
* On the Contributors page, within a "Code For America" how are brigades ordered by? Same for organizations within Code For All. In Code for Australia I get German organizations.
* If I click on Code For Newark it tries to go to http://civictechindex.org/contributors/www.codefornewark.org
