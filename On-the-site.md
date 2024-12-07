# Choosing a theme
One of the intitial proposals for the site's theme was [Dinky](https://github.com/pages-themes/dinky/tree/master), based on [this Jekyll site](https://sdimakis.github.io/moral_psychology/).
The chosen member to make the repository, SJ Rambano, did not, at the time (**20 November**), have the experience or breadth of knowledge to make the site run using this Jekyll theme.
Seeing as [al-folio](https://github.com/alshedivat/al-folio) had better documentation, tests were run until a test site was able to be deployed on **25 November**.
# al-folio
After several more tests to try and deploy the base theme properly, the site as it is right now was deployed in its template form without errors on **28 November**.
# Editing the site
Several issues were formally raised to document the process of getting the page contents up.
## Page content
[As mentioned](https://github.com/mms142-groupm-2024/mms142-groupm-2024.github.io/wiki/On-roles-and-tasks), a Google Docs file was used among members of the Content team to be able to write the site content simultaneously without running into clientside errors with GitHub Desktop. 
This Google Docs file was linked in the group chat as well as its own Issues page, where Content team members leave comments to tally any changes they made within the file as part of documentation.
## Page number
This was made as a go-between for the Content and Coding teams to know how many Markdown files to make for the report.
## Customizing the default templates
Several errors were raised in the automated workflows attached to this version of al-folio, including but not limited to Prettier code errors, broken links (when pages were deleted in properly customizing the template), and deployment errors in the initial tests due to differences in usernames (hence SJ Rambano's change in username tallied in the tables).

al-folio came equipped with several files in `_pages` and `_posts`, as well as sample BibTex citations within `_bibliography/papers.bib`. Any errors within the automated workflows came from deleting and moving some of these files, as well as any changes made to `dropdown.md` and `profiles.md`.
### Issues encountered
* Prettier code workflow raising an error every commit. Due to this workflow being part of the main template, the coding team decided not to disable the workflow and effectively ignored every error it raised, seeing as the errors raised did not result in any pages failing..
* Certain BibTex entries had problems due to formatting issues. This was remedied by using [Zotero](https://www.zotero.org/) and exporting citations as BibTex files en masse.
* Outdated versions of Jekyll, Bundler, and Ruby have resulted in early deployment errors. The solution found was to retrace the installation steps and updating each.
* Due to using `pages` instead of `posts`, publish dates cannot be added to the Markdown pages of the main articles. Adding them results in a 404 error.
    * Removing `<h3>Affiliations</h3>` and `<h3>Published</h3>` from <div class="authors-affiliations grid"> in `template.v2.js` results in deployment error.
`To be updated with any other noted issues found.`