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

 