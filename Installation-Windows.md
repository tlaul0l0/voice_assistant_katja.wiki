Assumes an installed Python 3.7 version and VLC media player.

### Clone Repository
``` 
$ clone https://github.com/tlau10/voice_assistant_katja.git
$ cd /voice_assistant_katja
``` 

### Create virtual python environment and activate it (always let it be activated from now on)
```
$ python -m venv pyvenv3.7 
$ .\pyvenv3.7\Scripts\activate
```

### Deactivate the virtual python environment (has to be activated if you want to start the voice assistant or install packages for the voice assistant!)
```
$ deactivate
```

### Upgrade pip
```
$ python -m pip install --upgrade pip
```

### Install pip packages
``` 
$ pip install -r .\pip_requirements.txt
``` 

### Install SnipsNLU language package de
``` 
$ python -m snips_nlu download de
``` 

### Start the voice assistant
``` 
$ python .\voice_assistant_main.py
``` 