# Data Storage Documentation

## Purpose of using `localStorage`
We use the browser's localStorage for storing information for all our widgets. It supports the design pattern of local first. 
Using localStorage for has the following advantages:
- localStorage allows data to persist even after the browser is closed or the page is refreshed. This ensures that users can come back to the application later and still find their tasks intact, providing a seamless user experience.

- localStorage fits well with the 'local first' pattern by storing data locally on the user's device. Moreover, since the localStorage data is stored locally on the user's device, it doesn't require sending data over the internet to a remote server

- Accessing data from localStorage is typically faster than making requests to a remote server which leads to improved performance and responsiveness.

- localStorage provides a simple and straightforward API for storing key-value pairs. It's easy to use and requires minimal setup.

By utilizing localStorage for our widgets, we embrace the local first pattern, ensuring that data is stored and accessed efficiently on the user's device which enhances performance and user experience while reducing reliance on external servers. Additionally, localStorage aligns well with the principles of minimalism, making it a suitable choice for storing our widgets' data.

## Arrays stored in localStorage for our project
- `moods`\
We use this array for the dashboard page's mood widget. It helps us keep track of the moods selected by the user for the different days and create/update our mood chart accordingly. The key-value pairs are date-mood pairs.

- `journal-list`\
We use this array for the Journal page to store the information for each journal entry created where every entry in the array would store the id, title, date and content of the journal entry. 

- `not-started`\
Used this for the Todo page to store details for the tasks in the Not Started column where each entry in the array stores the id, title, due date and label of each task in that column. 

- `in-progress`\
Similar to `not-started` but stores the details of tasks under In Progress column of Todo page.

- `done`\
Similar to `not-started` but stores the details of tasks under Done column of Todo page.

- `events`\
Used for Calendar page to store the details of each event created where each entry in the array stores the id, category, title, date, time and description for each event. 

## ADRs related to data storage
First we decided to use [SQLite](https://github.com/cse110-sp24-group30/cse110-sp24-group30/blob/main/specs/adrs/051024-Database-Choice.md) but shifted to [local Storage](https://github.com/cse110-sp24-group30/cse110-sp24-group30/pull/124) of browser as everyone was more familiar with it and it served the purpose for the project needs without requiring any additional setup. 
(Note: The ADR for data storage change to localStorage doesn't exist on the main branch as it got overwritten by another push. But we have linked the PR which recorded it.)