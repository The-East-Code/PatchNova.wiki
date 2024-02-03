## User Stories

## Date - 2.2.24

## 1. **Check Operating System Updates User Story**
*Title*: User Checks for Operating System Updates

*As a*: Laptop user

*I want*: To check if there are any available updates for my operating system

*So that*: I can ensure my system is up to date with the latest security patches and features.

*Acceptance Criteria*:
- The application displays the current hardware information upon launching.
- Upon clicking the “Check for Updates” button, the application asks for user consent to proceed with checking for updates.
- If consent is given, the application identifies the operating system and checks for available updates using the appropriate method (web scraping for Windows and iOS, command line for Linux).
- A dialog box displays the result of the update check, including instructions or update information.
- For Windows and macOS users, an option to open the browser to the update page is provided after checking for updates.

## 2. **Check Software Updates User Story**
*Title*: User Checks for Installed Software Updates

*As a*: Python developer

*I want*: To check if there are updates available for the Python packages I have installed

*So that*: I can update my packages to the latest versions for bug fixes and new features.

*Acceptance Criteria*:
- The user clicks on the “Check Software Updates” button to start the check.
- The application lists all installed Python packages and checks if there is a newer version available for each package.
- A dialog box shows up for each package indicating whether it is up to date or if an update is available, including the current and the latest version numbers.
- The application logs the outcome of each package checked.

## 3. **Change Log File Location User Story**
*Title*: User Changes the Location of Log Files

*As a*: Security-conscious user

*I want*: To change the default location where the application’s log files are stored

*So that*: I can secure the logs in a custom directory that I monitor regularly.

*Acceptance Criteria*:
- The user clicks on the “Choose Log Location” button to select a new directory for log files.
- A file dialog opens allowing the user to navigate to and select a new directory.
- Once a new location is selected, the application updates the file paths for the log handlers to the new directory.
- A dialog box confirms the update of the log file location.

## 4. **User Receives Update Notifications User Story**
*Title*: User Receives Notifications for Critical Updates

*As a*: System administrator

*I want*: To receive a notification if there is a critical update available for my operating system or software packages

*So that*: I can take immediate action to update the system for maintaining security and performance.

*Acceptance Criteria*:
- The application checks for updates in the background at a set interval.
- If a critical update is found, the application displays a custom dialog with the update details and urgency level.
- The dialog provides options to view more information or to remind the user later.
- The application logs the notification event and the user’s response.

## 5. **View Update History User Story**
*Title*: User Views History of Update Checks

*As a*: Regular user

*I want*: To view a history of all update checks performed by the application

*So that*: I can review which updates have been applied and when they were checked.

*Acceptance Criteria*:
- The application maintains a log of all update checks, including date, time, and the outcome of each check.
- The user can access a history section in the application that displays a list of all update checks.
- The history includes details such as the type of update checked (OS or software), the result (update found or up to date), and any actions taken by the user.
- The user can clear the history or export it for record-keeping purposes.

Drafted by: Negin Koushkakinejad