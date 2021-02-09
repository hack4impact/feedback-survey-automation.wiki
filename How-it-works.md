## How It Works

- The script runs on a cron job at a set time every day.
- It pulls Project Data from airtable and uses the registration date as well as existing form links to decide whether or not to send a form.
- If it decides a form is necessary, it makes a post request to an apps script providing the success metric questions as well as other form information.
- The apps script then creates the form and sends back the form urls to the main script, which are then emailed to chapters.
- When a form is created, the apps script stores information about it (such as the form id, the id of the project it belongs to, the time period of the form, whether or not it has been responded to yet, and when it was sent) in a google sheet.
- Every day, the apps script has its own cron trigger during which it checks whether or not forms have been responded to using the information in the google sheet. If it detects a new response, it updates the airtable success data and changes the "responded" status on the google sheet.
- If there is an error in pushing the data to the airtable, an email will be sent to the appropriate group/individual about the erroneous response.
