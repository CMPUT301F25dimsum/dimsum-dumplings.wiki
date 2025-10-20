# Create

![OrganizerAccountCreate](https://github.com/user-attachments/assets/f305faa0-904d-4731-af98-3a04d5b6ec40)

The user may navigate to this menu via the footer.

On opening the app, the user is prompted to sign up. If they've already signed up, they will be brought automatically to the create page. The create page provides them with a template to create their event. This includes:
* Title
* Organization name
* Registration deadline
* Filter tags
* Banner image
* Description
* Misc photos
* Lottery size
* Enable require geographic location
* Enable set limited registration pool
* Limited registration pool size (if set)
> * US 02.01.04 The software shall let organizers set a closing date for registration
> * US 02.01.01 The software shall let organizers create new events with name, date, and info
> * US 02.05.02 The software should randomly select a specified number of attendees to register for an event
> * US 02.03.01 The software should allow organizers to set size limits on waiting collection of events
> * US 02.02.03 The software should let organizers turn the geolocation requirement on or off
> * US 02.04.01 The software should allow organizers to upload images/posters on an event details page

# Events

![OrganizerAccountEvents](https://github.com/CMPUT301F25dimsum/dimsum-dumplings/blob/master/doc/figma/OrganizerAccountEvents.jpg)

The user may navigate to this menu via the footer.

Once the user creates an event, they will also be automatically brought to this menu. Here, they can re-edit their events or manage them. 
> * US 02.04.02 The software should allow organizers to update previously uploaded images/posters on an event details page

In the manage menu, the user will see a list of participants and their status. The can also filter participants by status. If the deadline is not over, all the statuses will be 'registered.' Clicking download will allow the user to download a QR code pointing to their event, or a CSV of all the participants. 
> * US 02.02.01 The software shall show organizers a list of all registered entrants
> * This can also be used to generate and download a unique qr code
> * US 02.06.05 The software should allow organizers to export a CSV format list of entrants who enrolled

If the organizer enabled geolocation, tapping a participant will put a point on the map where the registrant applied. 
> * US 02.02.02 The software should show a map with the locations where entrants joined the waiting list

The organizer can draw at their discretion, which will randomly select participants up to the specified amount to be invited. The rest will be waitlisted. After this, there are no more participants with registered status and the organizer cannot re-draw. The app will automatically notify all listening parties.  
> * US 02.05.01 The software should notify entrants if they win the lottery for an event
> * US 02.07.01 The software should allow organizers to send notifications to entrants on the event waiting list
> * US 02.06.01 The software should allow organizers to see a list of chosen entrants who are able to apply for an event
> * US 02.07.02 The software should allow organizers to send messages to all selected entrants
> * US 02.06.03 The software should allow organizers to see the entrants list of the events they host

If a registrant cancels, the app will automatically invite another participant with waitlisted status. The organizer can also select participants with 'invited' status and force a cancelation. The organizer can view cancelled participants. 
> * US 02.06.04 The software should allow organizers to cancel the entrants who didnt sign up
> * US 02.07.03 The software should allow organizers to send messages to all cancelled entrants
> * US 02.05.03 The software should select another applicant from the waitlist if a previously selected applicant rejects their invitation
> * US 02.06.02 The software should allow organizers to see a list of cancelled entrants

# Notifications 

![OrganizerAccountNotices](https://github.com/user-attachments/assets/e3b81086-6e08-44d7-b8e9-77b9d89032ad)

The user can navigate to this menu via the footer.
[text](url)
An organizer can receive notifications from Admin regarding event deletion or updates. 

# Profile 

![OrganizerAccountProfile](https://github.com/user-attachments/assets/632829b5-77c3-4672-8105-87b689bbe620)

The user can navigate to this menu via the footer. 

Behaves the same way as the entrant's profile. 