For the SMS reminding to work, you need to 
* Have all the clients' contact info stored in the Contacts of the business Google account.
  * The client you need to send SMS reminder to needs to have a valid mobile phone number in the contact info.
* An appointment event is created in the Calendar of the business Google account.
  * The title of the appointment needs to start with the full name of the client (matching that in the Contact), optionally followed by the word 'booking'. If it's followed by 'booking' you can further add more text to the title.
  * The appointment event needs to have a valid start date and time.

Note, appointment event creation can be and is recommended to be done using this Booking SMS Reminder app for the best guaranteed validity (will be explained below).

# Main Page

The Main page looks like this. Notice there is a few existing items in the Reminder List down there.

![main](https://github.com/user-attachments/assets/82d06125-400d-48f2-a77a-f5628e140498)

# Add Booking

You then can click the 'Add booking' button to add an appointment event. Or you can choose to manually add the event in the Calendar app and then it's your job to make sure the event title is conformant. The uncompleted 'Add booking' page looks like below.

![add-booking](https://github.com/user-attachments/assets/f41dc531-04ef-4594-b601-3f5dac59b00c)

In the 'Client Name' edit box. Type the name of the client. You can type a partial name, and all the clients that contain the string that you typed will be displayed in the dropdown list for you pick from instead of having to complete typing the full name. Note again only clients in the Contact of the business google account are displayed in the dropdown list.

Then you can specify the date, time, and duration of the appointment, which is straightforward. Once done, it looks something like this. (Personal/business detail masked, same below)

![add-booking-filled](https://github.com/user-attachments/assets/ee668c9c-a339-4299-bbbd-21109ce8737d)

You will click the 'Add' button. If 'Add Directly' is ticked, it will silently add the event to the Calendar, and you can verify that later (It may take a while for it to show in the Calendar app. But it should be almost instantly added to the calendar so the Reminders List will be updated if the event incurs a reminder).

If the 'Add Directly' is not ticked, it will take you to the Calendar app where all the information you just specified will be populated in an event creation page. One major thing is you need to make sure the proper business calendar is being selected. Apart from that, you usually don't need to change or add anything, unless required (for instance, to add a note or something). Then you click 'Save' button at the top. The Calendar event is just created.

![calendar](https://github.com/lincolnyu/BookingSMSReminder/assets/1314670/72d1ef9c-9f54-4071-aa4e-78b6a8a43f1d)

# Reminders List

Once a new event is added, you switch back to the Booking SMS Reminder app (if you are in the Calendar app). You click the 'Back to Main' button to get back to the main page. And if valid appointment events are created, again, i.e. 
* Title started with the name of a client that is in the Contact of the business google account.
* The Contact information provides a valid mobile phone number.

And if the appointment is occurring the next day,
Then the appointment will be shown in the Reminders List, with a checkbox at the front and the message to be sent displayed. By default, the check box is checked.

However, if the upcoming appointment is invalid, like with a client that is not in the Contact or with no mobile phone provided. An error item will be shown in the reminding list. And the checkbox at the front is not checkable.

The following is what the reminder list looks like with one valid item (first) and one invalid item (last). The item in the middle is a reminder that has already been sent (See below mechanism to not send messages twice).

![main-with-reminders](https://github.com/user-attachments/assets/b7ce22bd-86c0-443e-bde1-d94ab87b55f4)

You can click the 'Select All' button to select all the valid checkable items, and 'Unselect All' to unselect all of them.

Then if you click 'Send Selected' button, all the checked messages will be instantly sent via SMS to the corresponding clients. Then a dialog will be shown to confirm you how many messages were sent and to whom.

If the messages are sent successfully, you can open up the Message app and check and you will see the messages were sent to the recipients as expected.

The app has a mechanism to not send the same reminder SMS to the same recipient twice. So, once SMS is sent, with the appointment event remaining there, when you check the reminder list, you will see the reminder item for that event marked as 'Already sent' and uncheckable (above example). This prevents the clients from receiving duplicate messages. If you really want to send another message to the same recipient, unfortunately you have to SMS them manually.

You can also select reminders and click 'Dismiss Selected' to dismiss them (e.g. If they were already sent on a different device, or the client doesn't need to be reminded etc.) Once they are dismissed, they will be shown as dismissed in the Reminder List and greyed out.

# Settings Page

Clicking the 'Settings' button on the Main page takes you to the Settings page.

![Screenshot_20240901-015105](https://github.com/user-attachments/assets/4503ca3f-bbf4-466a-a41a-c91837f5d48a)  ![Screenshot_20240901-015115](https://github.com/user-attachments/assets/fafbc6d8-bf8a-4a71-846d-42b707953c13)

Here, you can configure a few parameters for the app
* Daily Notification Time: The time of each day when you want to get notified from the app to run the review and sending of the reminders. The app usually will only push a notification if there are reminders to attend to.
* Reminder Lead Time in Number of Days:
* Consultant/Practitioner Name: Staffer name to appear in the reminder sent to the client.
* Organization Name: Organization name to appear in the reminder sent to the client.
* Organization Phone: Organization phone number to appear in the reminder sent to the client.
* Message Template:
* Contacts Account Name:
* Calendar Account Name:
* Event Title Format:
* App Added Event Title Format:





And at the bottom, you can reset (delete) the two files that log the reminders that have been sent and the reminders that have been dismissed. So, for instance, if you reset the Sent Reminders Log, then all the sent reminders that are greyed out in the Reminders List will then become enabled, selectable and send-able again.

