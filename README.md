# Signal-assignment-reminder
Reads google sheets for assignements and sends reminders over signal
# Overview
This project is intended to be used with Google Sheets.
Regular users can make changes to the assignments in the sheet. This script will periodically read the Google Sheet using the Google API and send remiders about assignments over Signal to users.

This uses the [signal-cli](https://github.com/AsamK/signal-cli) to send the messages.

## Components
1. Google Sheets document
2. Google API key
3. Signal-cli
