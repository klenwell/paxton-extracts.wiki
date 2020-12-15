## Overview
This page documents installing these extracts on the [Python Anywhere web service](https://www.pythonanywhere.com) where they conveniently can be run remotely and shared.

The guide below assumes you have created a Python Anywhere account.

## Install
After logging into https://www.pythonanywhere.com/, follow the steps below.

### Create console
- New Console: > Bash > Rename
- e.g., https://www.pythonanywhere.com/user/:YOUR_ID/consoles/:CONSOLE_ID/

### Set up virtualenv
```
mkvirtualenv paxton-billing --python=/usr/bin/python3.8
workon paxton-billing
```

### Clone Github repo
```
# For main branch
git clone https://github.com/klenwell/paxton-extracts.git

# To clone a specific branch
git clone -b BRANCH_NAME https://github.com/klenwell/paxton-extracts.git
```

### Install pip requirements
```
pip install -r requirements.txt
```

### Configure secrets file
```
cp -v config/secrets.py{-dist,} 
vim config/secrets.py
```

## Test
You should now be ready to run the script:

    python main.py

---

These steps were originally documented on this (private) [Trello card](https://trello.com/c/v7e94GBQ).