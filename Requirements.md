# PatchNova System and Software Requirements Specification

## Table of Contents
1. [Introduction](#introduction)
2. [System Requirements](#system-requirements)
3. [Requirements.txt](#requirements-txt)


## Introduction

PatchNova is a software update management tool designed to streamline the process of checking and applying updates for operating systems and installed software. This documentation provides information on system requirements, installation instructions, and usage guidelines.

## System Requirements

Before installing and using PatchNova, ensure that your system meets the following requirements:

- **Operating System:** PatchNova is compatible with Windows, macOS, and Linux.

- **Python Version:** PatchNova requires Python 3.x. Verify that a compatible version of Python is installed on your system.

- **Dependencies:** The application relies on several Python libraries, which are listed in the `requirements.txt` file. Use the provided package manager (usually pip) to install these dependencies:

   ```bash
   pip install -r requirements.txt
   ```
## Requirements.txt

   The contents of `requirements.txt` include:
   ```plaintext
   beautifulsoup4==4.12.3
   bs4==0.0.2
   certifi==2024.2.2
   charset-normalizer==3.3.2
   distro==1.9.0
   docopt==0.6.2
   greenlet==3.0.3
   idna==3.6
   iniconfig==2.0.0
   markdown-it-py==3.0.0
   mdurl==0.1.2
   packaging==23.2
   pipreqs==0.4.13
   playwright==1.41.1
   pluggy==1.3.0
   pyee==11.0.1
   Pygments==2.17.2
   pytest==7.4.4
   python-dotenv==1.0.1
   requests==2.31.0
   rich==13.7.0
   soupsieve==2.5
   tk==0.1.0
   typing_extensions==4.9.0
   urllib3==2.2.0
   yarg==0.1.9
   ```

- **GUI Toolkit:** PatchNova uses Tkinter as the GUI toolkit. Ensure that your system supports Tkinter.

- **Web Browser:** Certain features may require access to a web browser. Ensure that a compatible web browser is installed.

- **Network Connectivity:** An internet connection is required for web scraping and checking for updates.

- **File System Permissions:** Ensure that the user has the necessary permissions for file read, write, and execute operations.

- **Memory and CPU:** The resource requirements may vary. Ensure that your system meets or exceeds the recommended hardware specifications.

- **Security Considerations:** Avoid running PatchNova with elevated privileges unless necessary. Follow security best practices.

