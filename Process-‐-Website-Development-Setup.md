Version: 2, 03/02/2026 (Jelle de Bruijn)

# Goal
The goal of this document is to help the reader set up the local repositories to work on the Klimaathelpdesk website in development. The commands described may vary depending on the OS used locally. For more extensive links to documentation, see the bottom of this page.

## Requirements
The following need to be installed locally:
* Python (version `3.11` or `3.12`)
* Postgres database
* npm and Node.js (version `18` for webpack, [Documentation](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm))

## Table of Contents
* [GitHub Access](https://github.com/KlimaatHelpdeskInternal/website/wiki/Website-Development-Setup#1-github-access)
* [Setting up Repositories](https://github.com/KlimaatHelpdeskInternal/website/wiki/Website-Development-Setup#2-setting-up-repositories)
* [Setting up the database](https://github.com/KlimaatHelpdeskInternal/website/wiki/Website-Development-Setup#3-setting-up-the-database)
* [Download media & install Webpack](https://github.com/KlimaatHelpdeskInternal/website/wiki/Website-Development-Setup#4-download-media--install-webpack)
* [Add the local development variables](https://github.com/KlimaatHelpdeskInternal/website/wiki/Website-Development-Setup#5-add-the-local-development-variables)
* [Documentation](https://github.com/KlimaatHelpdeskInternal/website/wiki/_new#documentation)

***

# Setup
For the setup, we install two repositories: **website** and **wagtail-helpdesk**. 
## 1. Github Access
1. Create a new SSH key locally: `ssh-keygen -t ed25519 -C [email address]`
2. Add the public key part to you GitHub account.

***

## 2. Setting up repositories
For this step, it is recommended that you set up a [virtual environment](https://docs.python.org/3/tutorial/venv.html) for the project. Install Python `3.11` or `3.12` [here](https://www.python.org/downloads/), then build the virtual environment (`psycopg2-binary` is not yet supported in `3.13` and `3.14`).
1. Navigate to the virtual environment and `Scripts/activate` to activate it.
2. Clone the website repository
`git clone https://github.com/KlimaatHelpdeskInternal/website.git klimaat-helpdesk` 
3. Then do the same for the wagtail repository: `git clone https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk.git wagtail-helpdesk`
4. Navigate to *klimaat-helpdesk* and install the requirements with `pip install -r requirements.txt`
5. Navigate to *wagtail-helpdesk* to make wagtail editable: `py -m pip install --editable wagtail-helpdesk`

*Note: make sure the git repository is inside the virtual environment, not the other way around! This way the env docs are not accidentally pushed to remote.*

***

## 3. Setting up the database
For this step, install PostGreSQL from the official website (See [Installation](https://www.postgresql.org/download/) and [Documentation](https://www.postgresql.org/docs/)). Activate the virtual environment before working inside it.
1. Open `psql` by typing it into the terminal, accept it's defaults and create a password.
2. Save the password to a textfile in an obvious location (outside of the git repository) and note it's path.
2. Create an empty database in *psql*: `CREATE DATABASE KlimaatHelpdeskDev;`
3. Create a local *superuser* in the repository: `py manage.py createsuperuser`
4. Download the database file from `\Stichting Klimaathelpdesk\WebDevelopers - General\databaseBackups\backup_KlimaatHelpdeskDevLaptopChris18032025.bak` and note it's path.
5. Restore the file into the empty database *KlimaatHelpdeskDev*: `pg_restore -U postgres -d KlimaatHelpdeskDev --clean --if-exists --verbose "[path to .bak file]"`

***

## 4. Download media & install Webpack
For this step, install npm and Node.js version`18` from the [documentation](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) and check whether they are installed by running `node -v` and `npm -v`. We will use them to install Webpack, for proper CSS generation.
1. Download the archive `Stichting Klimaathelpdesk\WebDevelopers - General\Media backup\media_backup_website_05122024.tgz` and note it's path.
2. Install Webpack: `npm install --save-dev webpack`
3. To generate a build for *main.css* and JavaScript, run `npm run build`
4. For automated script regeneration of the build (based on input), follow the next steps from this [StackOverflow Issue](https://stackoverflow.com/questions/60424844/do-i-need-to-run-npm-run-build-every-time-i-made-changes):
a. Run `npm install watch`
b. Add the watch command to *package.json* by setting it in the scripts tag: `"watch":"npm run build"`
Whenever an input file changes, run `npm run watch` to re-generate the build.

***

## 5. Add the local development variables
The following steps take place in the repository root of the virtual environment of *klimaat-helpdesk* 
1. Activate the virtual environment, then run `pip install dotenv`
2. Add a `.env` file and copy the following template into it (fill out the variables):
```
POSTGRES_NAME=KlimaatHelpdeskDev
POSTGRES_USER=postgres
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

POSTGRES_PASSWORD_FILE=[path to password file from step 3.2]
MEDIA_ROOT=[path to the media folder from step 4.1]

WAGTAILADMIN_BASE_URL=https://klimaathelpdesk.tst.fourdigits.dev
```
3. Navigate to `settings/development.py` and add the following lines of code to the 2nd row if this is not done yet (*03/02/2026*):
```
from dotenv import load_dotenv
load_dotenv()
```
***

In *klimaat-helpdesk*, activate the virtual environment and run with `python manage.py runserver`. Go to [http://127.0.0.1:8000/](http://127.0.0.1:8000/ 
), you should see the following:

<img width="1278" height="1032" alt="GetImage" src="https://github.com/user-attachments/assets/4564078c-be5b-4aa2-80c1-683ed718cf6d" />



# Documentation
* [Postgres installation](https://www.postgresql.org/download/) and [Documentation](https://www.postgresql.org/docs/)
* [NPM and Node.js installation](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
* [SSH key generation](https://www.bastionxp.com/blog/create-ssh-key-ssh-keygen-windows-mac-linux/)
* [Python virtual environments](https://docs.python.org/3/tutorial/venv.html)
* [Wagtail superuser](https://docs.wagtail.org/en/v5.1.3/getting_started/tutorial.html)
* [Node.js & npm installation](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
* [NPM Watch StackOverflow Issue](https://stackoverflow.com/questions/60424844/do-i-need-to-run-npm-run-build-every-time-i-made-changes)
