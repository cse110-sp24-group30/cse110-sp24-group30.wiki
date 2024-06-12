# Admin

## Github Branches
1. Main Branch - this will be our production branch. Code should be reviewed and tested before merging in this branch
2. Admin - this branch will concern all admin related material. This includes meeting notes, ADRs, design files, CICD pipeline changes, and other configuration / overall decisions.
3. Dashboard - this branch will contain all changes related to the overall dashboard. This includes all CSS, JS, and HTML files for the dashboard.
4. Todo - this branch will contain all changes related to the todo page. This includes all CSS, JS, and HTML files for the Todo page.
5. Calendar - this branch will contain all changes related to the calendar page. This includes all CSS, JS, and HTML files for the calendar.
6. Journal - this branch will contain all changes related to the journal page. This includes all CSS, JS, and HTML files for the journal page.
7. Dev - this branch will contain all changes related to the development of CI/CD pipeline. This includes files for setting up workflows, json packages and config files like for eslint and jsdoc. 
8. Login - this branch will contain all changes related to login page. This includes all CSS, JS and HTML files for that page along with functionality for logout from other pages as well. 

## Code Style

**Javascript**
- Use camel style for naming convention

**html**
- Use kebab style for naming convention

## Meeting notes
Throughout the quarter, we have had multiple sprints and retrospectives to ensure that the team is staying on track and get frequent updates from each of the team members. We documented the main points and kept track of those by updating the files inside `meetings` [folder](https://github.com/cse110-sp24-group30/cse110-sp24-group30/tree/main/admin/meetings). This ensured that even though some people were not able to make it to a meeting, they can get a general idea of what decisions were made regarding the project. This also includes notes from meeting with our TA and his recommendations and suggestions on how to proceed forward in the project.

## Testing
Even though we don't have tests for all the modules, we chose to prioritize extensive hand testing over end-to-end and unit testing due to the nature of our project, which requires nuanced human judgment to evaluate user experience and interface issues that automated tests might miss. Additionally, hand testing allows us to rapidly iterate and address specific, context-sensitive problems as they arise. While automated tests are valuable, our current focus on manual testing ensures a thorough and immediate understanding of the system's behavior in real-world scenarios. Hence, we wrote tests for journal and todo pages which even though not exhaustive, demonstrate the process we tried to adopt but chose hand-testing during code review and PR review to get faster updates.

## PRs and Issues
- We ensured that generally two people were reviewing a Pull Request so that it helps to make other people aware of what is going on in the project and reduces the bus factor. However, we also had sometimes only one person reviewed it, if the changes did not make any major changes to code base which would generally be the case for PRs related to documentation, notes, adding designs/UI changes. We also tried to ensure that commit messages are useful and the frequency of PRs is often and continuous instead of being minimal and spread out. 
- We also ensured that we were synchronously creating issues so that everyone knows what each member is working on so that there is no duplication of work and we efficiently divide tasks between each member. We also used labels for PRs and issues to correlate them to the pages for which they apply. 

## Relevant ADRs
- We switched from using [Trello to Github Project](https://github.com/cse110-sp24-group30/cse110-sp24-group30/blob/main/specs/adrs/053024-TrackingIssues.md) so that everything is in or close to our repo to promote the principle of Single Source of Truth. It ensures that when a new person looks at our project, it is easier for them to find everything at one place instead of keeping track of different sites for different purposes. This also increases the adaptability of our code in future. 
- We also updated our [branching structure](https://github.com/cse110-sp24-group30/cse110-sp24-group30/blob/main/specs/adrs/060224-Branch-Structure.md) to have some core branches along with main so that the repository is not cluttered with old/unused branches.