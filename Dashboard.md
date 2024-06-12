# Dashboard page documentation 

## Code Structure
The main functionality is encapsulated in the `init` function, which initializes the application by dynamically setting up the task, journal, and calendar elements, populating the mood chart, and adding event listeners for mood selection buttons. Moreover, event listeners handle navigation and logout functionality, ensuring smooth user interaction and proper session management.

## Support for Different Functionalities
- **Task Management**\
Displays the number of completed tasks.
- **Journal Management**\
Displays the number of journal entries.
- **Calendar Management**\
Displays the number of calendar events.

Helper functions (`getJournals`, `getEvents`, `getDoneTasks`) retrieve journal entries, calendar events, and completed tasks from local storage.
- **Mood Tracking** \
Allows users to select their mood for the day and visually tracks it on a monthly mood chart. The `populateMoodChart` function populates the mood chart with days of the current month, coloring the days based on saved moods from local storage.
The `updateMoodChart` function updates the mood chart with the selected mood for the current day and saves the updated mood to local storage.

- **Navigation** \
Enhances navigation by having a navigation bar to all other pages and display a loading screen if necessary.
- **Session Management**\
Handles user logout by clearing session and local storage data.

## Additional Tools
- **localStorage**\
We used the `moods` array to keep track of the recorded mood for the specific date (stored in the format YYYY-MM-DD). 

## Issues and PRs related to the dashboard page
- [Issues](https://github.com/cse110-sp24-group30/cse110-sp24-group30/issues?q=is%3Aissue+is%3Aclosed+label%3Adashboard)
- [PRs](https://github.com/cse110-sp24-group30/cse110-sp24-group30/pulls?q=is%3Apr+label%3Adashboard+is%3Aclosed)

## Potential Improvements
- We could have support for changing the language, add more support for accessibility and can have a progress bar depicting how much progress we made with respect to the number of tasks being done, journal entries written and calendar events created. 