Setting up ChatBot 
deploy app.py in respective server(Ensure server and remote machine should be in same network)

Setting Up Script in Remote Machine

List of Files:
* intents.json
* configuration.json
* chatbot_model.py
* chatbot_api.py

intents.json : this files contains all the utterances for chatbot , more you add phrases ,chatbot would become more robust and helpful

you can extend chatbot functionality by adding more intents in intents.json

configuration.json: this file contains test vs script file mapping (For now i have put only files with .py extension, we can definately modify this for other files as well, for .sh, .bat)

Lets talk more about handling different kind of scripts
in line no 103 of chatbot_api.py
subprocess.call(['python', path])
i have used python "filename.py" to trigger for now, this step can be made generic for other automation scripts.
will add this feature in next release.

once you are done with adding changes to configuration and intents.json
run chatbot_model.py to generate chatbot-model.pkl and chatbot-data.pkl

now chabot_api.py is ready for leverage.

 







