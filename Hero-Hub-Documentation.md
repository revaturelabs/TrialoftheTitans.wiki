# Hero Hub Component Documentation
## Style Variables
Append -primary or -secondary to retrieve the appropriate color. 
Must be within var( ) statement.
* --user-team: The team colors of the current context user
* --lead-team: The team colors of the current leading team
* --alchemy : The team colors of Team Alchemy
* --amplifire : The team colors of Team Amplifire
* --synergy : The team colors of Team Synergy
* --vanquish : The team colors of Team Vanquish

## Communication Suite
### Events
* TabSelectEvent - Used to notify the outer components that a tab has been selected.
  * tabName (String) - A string containing the name of the selected tab.
* MessageSendEvent - Used to notify the other components that a message has been sent to the active group.
  * message (String) - A string containing the message contents.
  * activeTab (String) - A string containing the name of the active tab.
### Communication
Description: Used to show the current context user's chatter feed and create new chatter messages.

Attributes:
* userGroups (Object[]) - A list of CollaborationGroup's storing the chatter group id and name for all chatter groups the context user is a member of.
* lastInterval (String) - A string containing the last interval from setInterval so that it can be cleared when a new group is selected.

Private Methods:
* DoInit - Used to initialize the component with the groups the context user is in.
* OnHeaderClick - Used to collapse and shrink the feed box.
* ChangeTabs - Handles the TabSelectEvent and populates the chatter messages with the new tab group.
* SendMessage - Handles the MessageSendEvent and posts the message to the active chatter group

Helper Methods:
* ExpandFeed - Swaps the feed classes to expand the feed box.
* CollapseFeed - Swaps the feed classes to collapse the feed box.
* ExtractAndSetGroupNames - Gets the names of groups from a list of CollaborationGroup's and populates tabs with them.
* GetGroupIdFromTabName - Given a valid name for a group, returns that group's ID. Otherwise, returns an empty string.
* RefreshFeed - Retrieves the content from the input group ID and refreshes the content view.

### CommunicationFeedControl
Description: Used to control the display of group tabs, message composition, and chatter messages.

Attributes:
* tabs (String[]) - A list of tabs to display representing the names of the context user's chatter groups.
* activeTab (String) - A string containing the tab that is currently selected.
* currentContent (Object[]) - A list of FeedItem's containing the content for CommunicationFeedItem components to display.
* loading (Boolean) - Controls whether the loading spinner should be rendered.

Private Methods:
* NewTabLoad - Used to display the loading spinner when the TabSelectEvent is fired.
* NewMessasgeLoad - Used to display the loading spinner when the MessageSendEvent is fired.

Public Methods:
* PopulateTabs - Used to populate the list that contains all of the tab names.
* SwapTabs - Used to swap active tabs to the selected tab.
* AddPostedMessage - Used to add a message to the content list of the active tab. Note that this method is visual only, it will not actually post the message to the chatter group. Use the SendMessage method of the Communication component to send a message via a MessageSendEvent.

### CommunicationFeedItem
Description: Used to display chatter messages from a chatter group.

Attributes:
* content (Object) - A FeedItem containing the content for this component to display

Contains No Methods

### CommunicationFeedTab
Description: Used to create a tab containing a group the context user is a part of.

Attributes:
* index (Integer) - An integer describing where in the tab list the tab resides.
* tabName (String) - The name of the tab that the tab should display.
* activeTab (String) - The currently selected tab.

Private Methods:
* TabSelected - Fires the tab selected event when a non-active tab is clicked.

### CommunicationFeedCompose
Description: Used to create a text area for the user to input their desired chatter message and send that message.

Attributes:
* activeTab (String) - The currently selected tab.

Private Methods: 
* SubmitMessage - Retrieves the text input, clears the text box and fires the MessageSendEvent.

# Hero Hub Apex Class Documentation

## CommunicationController
Description: This class is used to interface with the server in order to retrieve and create chatter posts.

Public Methods:
* GetGroups() - Returns all the chatter groups the current context user is a part of, or an empty list if they are a part of no chatter groups.
* GetGroupContent( String groupId ) - Returns all the chatter messages from the group id passed in, or an empty list if an invalid id is given.
* PostMessageToGroup( String groupId, String message ) - Posts the string passed into message to the group with the id passed in groupId. It will then return a FeedItem of the created message, or null if an invalid group was specified.

Private Methods:
* GetContextUserId() - Returns the id of the current context user.

- [x] Tests Written? 

Code Coverage: 100%