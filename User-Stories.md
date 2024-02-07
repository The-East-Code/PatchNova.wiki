## User Stories

## Date - 2.2.24

## 1. **Check Operating System Updates User Story**
*Title*: User Checks for Operating System Updates

*As a*: Computer user whether personal or professional 

*I want*: To check if there are any available updates for my operating system

*So that*: I can ensure my system is up to date with the latest security patches and features.

*Acceptance Criteria*:
- The application displays the current hardware information upon launching.
- Upon clicking the “Check for Updates” button, the application asks for user consent to proceed with checking for updates.
- If consent is given, the application identifies the operating system and checks for available updates using the appropriate method (using the systems built in update platform pulling those updates for Windows and iOS, command line for Linux).
- A dialog box displays the result of the update check, including instructions or update information.


## 2. **Check Software installed on OS and Version **
*Title*: User Checks for Installed Software 

*As a*: Developer, or any IT professional, or personal user

*I want*: To check current version information for any software I have installed on my OS in one 

*So that*: I can update my packages to the latest versions for bug fixes and new features, this is also very helpful when troubleshooting software and hardware issues.

*Acceptance Criteria*:
- The user clicks on the “Installed Software” button to start the check.
- The application lists all installed Programs and packages and provides the installed version for each package and program installed on OS.


## 3. **View Log File User Story**
*Title*: User opens the Location of Log Files

*As a*: Superuser or IT Pro

*I want*: View the application’s log files 

*So that*: I can that I monitor update history regularly and also use to assist me with errors in troubleshooting.

*Acceptance Criteria*:
- The user clicks on the “View Logs” button to show the directory for log files.
- A popup window opens with two tabs for update history and error logs.


## 4. **View Update History User Story**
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