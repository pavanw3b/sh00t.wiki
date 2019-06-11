If you like to set up everything on your own, here's the steps:
### Installation:
1. Get the latest Sh00t: `https://github.com/pavanw3b/sh00t/`
Clone (requires `git` installed): 

`git clone https://github.com/pavanw3b/sh00t.git` or download the latest code as zip and extract it.

2. [Install Python3](https://www.python.org/downloads/) if not installed already. Note that it's Python 3, not Python 2.

3. [Install Pip3](https://pip.pypa.io/en/stable/installing/) if not installed already. Make sure to install Python 3 pip, not Python 2.

4. Navigate to Sh00t directory on your Terminal: `cd sh00t`

5. Install virtualenv for the user: `python3 -m pip install virtualenv --user`

6. Create a new Py3 virtual environment `python3 -m virtualenv env -p python3`

7. Activate virtual environment: `source env/bin/activate`

8. Install the dependencies: `pip install -r requirements.txt`

9. Create db definitions: `python3 manage.py makemigrations`

10. Set up database:`python3 manage.py migrate`

11. Create a user account, follow the UI: `python3 manage.py createsuperuser`

12. Load default OWASP & WAHH Methodologies: `python3 reset.py first_timer`

13. Start the server `python3 manage.py runserver`

### Start Sh00t later
1. Navigate Sh00t (outer directory): `cd sh00t`
2. Activate virtualenv: `source env/bin/activate`
3. Start Sh00t: `python3 manage.py runserver`

### Upgrade
1. Stop Sh00t if running: `Ctl + C`
2. Navigate Sh00t (outer directory): `cd sh00t`
3. Get latest code: `git pull`
4. Activate virtualenv: `source env/bin/activate`
5. Apply database changes if any: `python3 manage.py migrate`
6. Start Sh00t: `python3 manage.py runserver`