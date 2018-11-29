Analytics tracker requires Python3, [Pip](https://pypi.org/project/pip/) and [Virtual environment](https://virtualenv.pypa.io/en/latest/installation/) be installed on your system.

### Using Makefile
Use make utility(Linux only) to:
- initialize app (load dependencies, initialize db):
```
make dp
```
- run app (only if *dp* done)
```
make run
```
- run tests
```
make test
```

### Manual setup
Navigate to 'analytics-tracker' project root and setup virtual environment:</br>

<sub>On Windows</sub>
```
py -3 -m venv venv
```
<sub>On Mac, Linux</sub>
```
virtualenv venv -p python3;
```

<br>Activate the environment: <br>
<sub>On Windows</sub>
```
venv\Scripts\activate
```
<sub>On Mac, Linux</sub>
```
. venv/bin/activate
```

<br>Install packages: <br>
```
pip install -r requirements/common
```

<br>Set environment variables to configure an app <br>
<sub>On Windows</sub>
```
SET APP_CONFIG_FILE=config/development.py
```
<sub>On Mac, Linux</sub>
```
export APP_CONFIG_FILE=config/development.py
```

<br>Make initial database setup <br>
```
flask db upgrade
```

<br>**Run application** <br>
```
flask run
```

**Test application** <br>
Set APP_CONFIG_FILE to config/testing.py and than
```
pytest
```