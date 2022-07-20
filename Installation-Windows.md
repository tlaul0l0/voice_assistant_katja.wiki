Requires Python 3.7, NPM and VLC media player.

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

### Install Node packages
``` 
$ npm install axios cheerio
``` 

### Download .scorer file and move it to folder _02_speech_to_text
```
$ https://coqui.gateway.scarf.sh/german/AASHISHAG/v0.9.0/de-aashishag-1-prune-kenlm.scorer
```

### Download .pbmm file and move it to folder _02_speech_to_text
```
$ https://coqui.gateway.scarf.sh/german/AASHISHAG/v0.9.0/model.pbmm
```

### Create picovoice.key file in folder _01_wake_word_detection
``` 
$ insert key from picovoice console: https://console.picovoice.ai/login
``` 

### Create telegram_bot.key file in folder _04_dialog_manager/manual_learning and insert telegram_bot.key

### Run the mensa_data_parser.py script to get the latest menu
``` 
$ python .\_04_dialog_manager\mensa_parser\mensa_data_requester.py
``` 

### Start the voice assistant
``` 
$ python .\voice_assistant_main.py
``` 