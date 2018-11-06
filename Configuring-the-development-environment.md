## Installing dependencies:

1. You will need a MySQL Installation

2. Once installed you'll need to create a database and a user who can access that database according to the connector URL in `config.py`
* CREATE DATABASE marketplace;
* CREATE USER 'marketplace'@'localhost' IDENTIFIED BY 'seniordesign';
* GRANT ALL PRIVILEGES ON \*.\* TO 'marketplace'@'localhost';
* ALTER USER 'marketplace'@'localhost' IDENTIFIED WITH mysql_native_password BY 'seniordesign';

2a. Go into %ProgramData% -> C:\ProgramData\MySQL\MySQL Server 8.0 and update the my.ini setting
default_authentication_plugin=mysql_native_password
2b. ALTER USER 'marketplace'@'localhost' IDENTIFIED WITH mysql_native_password BY 'seniordesign';
3. It is recommended to configure a virtual environment for the dependencies using Python 3's built in [venv module](https://docs.python.org/3/library/venv.html).

4. You can install all of the requirements needed for the project using `pip install -r requirements.txt`

### Windows
1. Install package from this website (https://www.lfd.uci.edu/~gohlke/pythonlibs/#mysqlclient)

## Running the server
1. Set the Flask environment variable to development using `export FLASK_ENV=development`

2. Set the Flask app variable to `run.py` using `export FLASK_APP=run.py`

3. Run the server with `flask run`