For the SMS reminding to work, you need to 
* Have all the clients' contacts in the Contacts of the business Google account.
* The client you need to send SMS reminder to needs to have a valid mobile phone number in the Contacts.
* An appointment event is created in the Calendar of the business Google account.
* The title of the appointment needs to start with the full name of the client (matching that in the Contact), optionally followed by the word 'booking'. If it's followed by 'booking' you can further add more text to the title.
* The appointment event needs to have a valid start date and time.

Note, appointment event creation can be done using this Booking SMS Reminder app for the best guaranteed validity.

The UI looks like this to start with.

![Screenshot_20240705-230349](https://github.com/lincolnyu/BookingSMSReminder/assets/1314670/850aac22-1999-4c59-8ab2-369193449d5e)

You then can click the 'Add booking' button to add an appointment event. Or you can choose to manually add the event in the Calendar app and then it's your job to make sure the event title is conformant. The 'Add booking' page looks like below.

In the 'Client Name' edit box. Type the name of the client. You can type a partial name, and all the clients that contain the string that you typed will be displayed in the dropdown list for you pick from instead of having to complete typing the full name. Note again only clients in the Contact of the business google account are displayed in the dropdown list.

Then you can specify the date, time, and duration of the appointment, which is straightforward.

After that you can click the 'Confirm and add booking' button and it will take you to the Calendar app where all the information you just specified will be properly populated in an event creation page. You usually don't need to change or add anything, unless required (for instance, to add a note or something). Then you click 'Save' button at the top. The Calendar event is just created.

Then you can switch back to the Booking SMS Reminder app. And you click 'Back to main' button to get back to the main page. And if valid appointment events are created, again, i.e. 
* Title started with the name of a client that is in the Contact of the business google account.
* The Contact information provides a valid mobile phone number.
And if the appointment is occurring the next day,
Then the appointment will be shown in the Reminding List, with a checkbox at the front and the message to be sent displayed. By default, the check box is checked.

However, if the upcoming appointment is invalid, like with a client that is not in the Contact or with no mobile phone provided. An error item will be shown in the reminding list. And the checkbox at the front is not checkable.

You can click the 'Select All' button to select all the valid checkable items, and 'Unselect All' to unselect all of them.

Then if you click 'Send Selected' button, all the checked messages will be instantly sent via SMS to the corresponding clients. Then a dialog will be shown to confirm you how many messages were sent and to whom.

If the messages are sent successfully, you can open up the Message app and check and you will see the messages were sent to the recipients as expected.