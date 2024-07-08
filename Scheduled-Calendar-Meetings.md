This document describes the APIs of Calendar Meeting and their usage in SDK’s, which is available from v3.2.0 onwards.
### NOTE : Calendar APIs are not applicable for Guest Users

## List API

```kotlin
list(fromDate: Date?, toDate: Date?, CompletionHandler<List<CalendarMeeting>>()
```

The list api takes in the following parameters:

<b> fromDate : </b>Date parameter, used as a filter to list only those meetings whose end time is equal to or greater than the fromDate value. If null value is provided, then all meetings that start from 7 days prior to the current date will be listed

<b> toDate : </b> Date parameter, used as a filter to list only those meetings whose start time is equal to or less than the toDate value. If null value is provided, then all meetings that end after a 30 days from the current date will be listed.

<b> CompletionHandler<List<CalendarMeeting>> : </b> Returns the list of calendar meetings.

<br/>

### NOTE: The list api can only provide meetings that were scheduled from past 7 days till next 30 days from current date. This is the max range for which meetings will be listed. 

<br/>

Example : Let’s say user has meeting scheduled for 1:00 P.M to 2:00 P.M (Meeting 1),1:15 P.M to 1:45 P.M (Meeting 2), 1:30 P.M to 2:30 P.M (Meeting 3),  3:00 P.M to 3:30 P.M (Meeting 4), 3:30 P.M to 5:00 P.M (Meeting 5) on current day and the fromDate and toDate are of time 2:00 P.M to 3:00 P.M. Then the list api will provide Meeting1, Meeting 3 and Meeting 4. 

<br/>

## Get calendar meeting by ID API

```kotlin
getById(meetingId: String, CompletionHandler<CalendarMeeting>()
```

The api takes in the following parameters:

<b> meetingId : </b> The id of the meeting object

<b> CompletionHandler<CalendarMeeting> : </b> Return the calendar meeting matching the meetingId.

<br/>

## Set event observer API

```kotlin
fun setObserver(observer: CalendarMeetingObserver?)
```

Sets an observer to listen to the following events

<b> CalendarMeetingAdded: </b> This event is fired when a new calendar meeting is created. You get the meeting object with this event.

<b> CalendarMeetingUpdated: </b> This event is fired when an existing calendar meeting is updated, for example: Title of meeting is changed. You get the updated meeting object with this event.

<b> CalendarMeetingRemoved: </b> This event is fired when an existing calendar meeting is deleted. You get the meeting id with this event.

<br/>

## Move meeting support
Checks if the move meeting feature is supported for the given calendar meeting.
```kotlin
 isMoveMeetingSupported(meetingId : String)
```
This API takes in the following parameters:

```
meetingId: The id of the meeting object
```

The api returns:
```
Boolean: Returns true when the move meeting feature is supported for this calendar meeting.
```
<br/>

## The isOngoing attribute in CalendarMeeting

isOngoing: This boolean value can be used to indicate if a meeting is ongoing. The boolean value is true for meetings that are ongoing and have been joined on another device by the same user.

<br/>

## The canJoin attribute in CalendarMeeting

canJoin : This boolean value can be used to indicate if a meeting can be started or joined. The boolean value is true for meetings that are about to start (usually a few minutes before the start time) and is true when a meeting is ongoing. 

When a meeting ends, user is notified by the CalendarMeetingUpdated event where the canJoin boolean will be false. And CalendarMeetingUpdated event is fired with canJoin as true, when a meeting can be started, or when user boots up SDK and a meeting is in progress.


