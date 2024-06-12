# Calendar Documentation

## Code Structure

>

The program allows the user to add events for any day using three different views, month view, week view, and day view where it initially loads them if they exist in the localStorage. There are even listeners for the individual days (in the month and week view) where the user can press on them and then will be show a screen with the name of the event, date, time, description, and the type of event. When an event is added to the current day, on the left side of the screen you are able to see the name and the description of that event and followed by an edit and a delete button.

## Support for different functionalities

>

The calendar has various functionalities:

- **Adding events with pressing days** \
When in month or week view (`renderMonthView` and `renderWeekView` are the corresponding functions), the user can add an event for any desired day by simply clicking on it. Once clicked on the desired day, a pop up will appear on the screen with the details about the event that the user can change. Then there are two buttons in the bottom of the pop up, a submit and a cancel button. The submit button ('saveEvent` and `editEvent` are corresponding functions) will send the event to the localStorage and populate the calendar and the cancel button will close the pop up.

- **Editing pre existing events** \
Users can edit the events that populate on the left side of the screen by pressing the edit button. Once the edit button is pressed (there is an event listener for the edit button), the same pop up shows on the screen with the pre loaded details about the event, allowing the user to change it to their desired information.

- **Hour by hour view** \
Users can click on the day view (`renderDayView` is the corresponding function) to see an hour by hour view of the current day's events. When the day button is clicked, the function is called and the divs for each of the tasks on that day are populated into the day view. Each div is placed into its corresponding hour and when there are multiple events in the same hour, the space is divided by the number of events and split into equal parts

- **Update Todo page if task deleted**\
Users can delete a task on Todo page from Calendar page using the `removeTask` function which ensures that if a task exists on the Todo page it will get deleted if it is deleted from the Calendar page.

## Additional Tools
- **localStorage**\
We use the `events` array to store the various events we want to display on the calendar page where we store details about id, title, time, date, description and category. 

## Relevant PRs and Issues
- [Issues](https://github.com/cse110-sp24-group30/cse110-sp24-group30/issues?q=is%3Aissue+is%3Aclosed+label%3Acalendar)
- [PRs](https://github.com/cse110-sp24-group30/cse110-sp24-group30/pulls?q=is%3Apr+is%3Aclosed+label%3Acalendar)

## Potential Improvements
- To increase the sync between todo and calendar, we can have edit functionality synced as well such that if a user edits a task on calendar page, it updates on the todo page as well. 