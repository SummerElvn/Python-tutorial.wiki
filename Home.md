Welcome to the Python-tutorial wiki!

Trainer website : http://mongofactory.com/cs/now.html


Projects : https://pypi.org/


http://garuda.pythonanywhere.com


https://pymotw.com/3/


**Web frameworks **: Flask
***


pip install flask

from flask import Flask
--------------------------------------
app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello, World!'

---------------------------------------
save above as hello.py

> set FLASK_APP=hello.py
> set FLASK_ENV=development
> flask run
flask run