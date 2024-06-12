# To-Do List Documentation

## Code Structure
The program dynamically adds tasks to the three columns - Not Started, In Progress, Done where it initially loads them if they are pre-existing in localStorage. Then we have event listeners for 'Add New Task' buttons in the Not Started and In Progress column which add a new task to the DOM. Along with the tasks, we set up the drag and drop functionality for all the tasks so that they can facilitate easy transfer from one column to another. We add an Edit modal as well which remains hidden until the edit icon on any of the tasks is clicked. Moreover, the program dynamically updates the number of tasks in each column based on the length of their respective arrays in the localStorage. We also provide the option to update the label of any task and it updates it in the localStorage as well.  

## Support for different functionalities
The To-Do supports various functionalities:
- **Adding Tasks with Random Titles** \
When a user adds a new task by clicking the "New Task" button in either the "Not Started" or "In Progress" columns, a new task element is dynamically created in the DOM using the `createToDoElement` function. This function generates a random title for the task by selecting one from a predefined list of titles stored in the `generateRandomTitle` function. The new task is then appended to the corresponding column, and its details are stored in localStorage. 

- **Editing Tasks along with Due Dates** \
Users can edit tasks by clicking the edit button associated with each task. This action opens a modal where users can modify the task's title, due date, and label. When the user submits the form in the modal, the `updateTaskDetails` function is called to update the task's details in both the DOM and localStorage. This ensures that changes made to tasks persist across sessions.

- **Deleting Tasks** \
Tasks can be deleted by clicking the delete button associated with each task. When this button is clicked, the corresponding task element is removed from the DOM, and its details are deleted from localStorage using the `removeTask` function. Additionally, the task count is updated to reflect the deletion.

- **Dragging and dropping from one column to another** \
The application supports drag-and-drop functionality, allowing users to move tasks between columns. Tasks can be dragged by clicking and holding the task element, then dropping it into another column. The `handleDragStart`, `handleDragEnd`, `handleDragOver`, and `handleDrop` functions manage the drag-and-drop behavior. When a task is dropped into a new column, its details are updated in the DOM and localStorage to reflect the change in category.

- **Calendar Widget Sync**\
Tasks added to the "Not Started" or "In Progress" columns are synced with a calendar feature. When a new task is added, an event is created in the calendar with the task's title, due date, and category label. This ensures that tasks added to the to-do list are also reflected in the calendar for better organization and scheduling. The `addEventToCalendar`, `updateCalendarEvent`, and `removeFromCalendar` functions handle the synchronization between tasks and the calendar.

## Additional Tools/Dependencies used
- **Drag and Drop Javascript API** \
Leveraged to implement the drag-and-drop functionality for moving tasks between columns. We referred to the API's [documentation](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API).

- **localStorage** \
Used to store task data locally within the user's browser, allowing tasks to persist across sessions. It also supports the design pattern of local first. We use the `not-started`, `in-progress` and `done` for keeping track of the tasks in the 3 columns which include information about id, title, due date, and label. We also call the `events` array so that calendar page is in sync with todo page.

## Linking with Other Files
The to-do page seamlessly integrates with other widgets, fostering a smooth user experience facilitated by the navigation bar located in the header of the page. This navigation bar allows users to transition effortlessly between different sections of the application, ensuring intuitive navigation.

Moreover, the to-do functionality synchronizes with the calendar widget in real-time. Whenever a new task is created in either the 'Not Started' or 'In Progress' columns, corresponding updates are immediately reflected in the calendar. This synchronization is achieved by executing functions that access the 'events' array from the browser's localStorage. These functions enable the to-do application to make timely modifications to the 'events' array whenever a task is created, edited, or deleted. As a result, the calendar widget remains synchronous with the tasks listed in the to-do list, providing users with an up-to-date overview of their schedule.

## Issues and PRs corresponding to the To-Do page
- [Issues](https://github.com/cse110-sp24-group30/cse110-sp24-group30/issues?q=is%3Aissue+is%3Aclosed+label%3A%22to+do+list%22)
- [PRs](https://github.com/cse110-sp24-group30/cse110-sp24-group30/pulls?q=is%3Apr+is%3Aclosed+label%3A%22to+do+list%22)

## Potential Improvements
Even though we tried to cover a lot of aspects during the course of the project, here are some potential improvements we could have gotten to if we had more time:
- Having a fall back for drag and drop functionality in case of mobile ui.
- Include more fields like description, time for creating more descriptive and helpful tasks.
- Have more exhaustive tests including unit and integration tests for checking each and every functionality of the page.
- Keep the todo page more in sync with the changes on the calendar page such that any editing of task on calendar, reflects on todo as well.
- Have the option to change the language of the text and increasing accessibility by supporting navigation through only keyboard keys like tab.