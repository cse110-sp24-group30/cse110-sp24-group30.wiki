# Journal Documentation

## What is a Journal?
The journal for our project is a way for users (potential developers) to document and store their thoughts and processes in a single area. Essentially, the journal is like a "diary" or a "blog post" for users to have a way to store whatever they want in text. In our case, we want our users to create multiple journals that are different in a way such that they create journals depending on the day of the week or a particular week.

## What features does it have?
The Journal supports the following functions:
* **Adding a Blank Journal with a Random Title**
  > Users can add a new journal onto the page by clicking the "Add Journal" button. 

  > When they press the button, a new journal "widget" is displayed onto the page with a randomly-selected predefined title.

* **Deleting a Journal**
  > Users can delete a journal by pressing the "Delete" button on the journal widget. When the delete button is pressed, a pop-up will appear asking for confirmation to delete the journal.

* **Editing a Journal**
  > Users can edit a journal by pressing the "Edit" button on the journal widget.

  > When users press the button on the journal widget, they will go into a "edit mode", where a pop-up appears on the page that covers most of the page. The pop-up is split into two boxes: on the left is where the user types in whatever they want in markdown and on the right is where the user will see a preview of what they had entered on the left box in markdown syntax.

  > There is also a "Save" and "Cancel" button within the pop-up for the user to save their content, link the following journal to the corresponding calendar date, and to cancel changes to the journal.

  > There is also a journal creation date on the top-right of the pop-up.

* **Searching for a Journal**
  > Users can search for specific journal(s) based on the title of the journal(s) through a search bar. The journals get filtered based on the title.

## How to use the Journal?
1. Press the "Add Journal" button
2. Press the "Edit" button on the Journal Widget
3. On the left box, proceed to type in anything in *markdown* syntax
4. Once editing a journal is completed, press the "Save" button to save the journal

## Code Structure
The structure of the journal is split into 3 core parts: the journal app, the "modal" or the journal content, and localStorage.

### Journal App
The journal app is the container that holds the journal widgets displayed onto the page. It includes the "Add Journal" button and then beyond that, journal widgets are dynamically created and displayed. The journal widgets are dynamically created depending if there exists journals in localStorage. If there are existing journals in localStorage, then journals are fetched from localStorage to be displayed onto the page. Additionally, if the "Add Journal" button is pressed, a blank template of a journal widget is created with a random title.

### Journal Content
The contents of journal(s) is stored in a container called the "modal". Each journal has its own content value, specifically a markdown input and a html output. Whenever the user selects a particular journal, all other journal contents are hidden. Additionally, there is an overlay that occurs to partially darken the surrounding page of the pop-up. Likewise, localStorage stores the journal's content (specifically the markdown input).

### localStorage
The localStorage is the main method to store the journals' data. For journals, localStorage is used in a way to store an array of objects. In this case, localStorage stores a key called `journal-list` and its value is an array of objects (which each object is a journal). Within a journal object, it stores the `title` of the journal, the unique `id`, the creation `date`, and the markdown `content`. By doing so, it is possible to create a journal widget and the corresponding content of a journal to be displayed on page dynamically.

##
Two CDNs were used for the journal page. These were used to make the journal page's functionality more polished.

1. [Marked](https://github.com/markedjs/marked)
  > This is used to convert Markdown syntax into Formatted HTML
2. [SweetAlert2](https://sweetalert2.github.io/)
  > This is used for the buttons to have feedback for the user (i.e. deleting a journal, saving a journal)

## ADRs
- [Decision on page content](https://github.com/cse110-sp24-group30/cse110-sp24-group30/blob/main/specs/adrs/051424-JournalPage.md)
- An initial decision was made to link a journal to the calendar based on the date of creation of the journal. There was a blank function template of a "link to calendar" button for the journal upon accessing the edit-mode, however, due to the limited time constraints, this functionality was overall removed as implementing the function to do so would need more time than expected.