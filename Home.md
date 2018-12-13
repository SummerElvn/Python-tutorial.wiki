Welcome to the Python-tutorial wiki!

Trainer website : http://mongofactory.com/cs/now.html


Projects : https://pypi.org/


http://garuda.pythonanywhere.com


https://pymotw.com/3/


**Web frameworks **: Flask
***


pip install flask

-----------------------------
`from flask import Flask`

`app = Flask(__name__)`

`@app.route('/')`
`def hello():`
    `return 'Hello, World!'`
----------------------------
save above as hello.py

`> set FLASK_APP=hello.py`
`> set FLASK_ENV=development`
`> flask run`

`#Dynamic `
`@app.route('/env1')`
`def env():`
    `strng="<html>"`
    `strng+="<head><style>h1 {color:blue;}p {color:blue;}trh1 {color:blue;}</style><title>Env_Variables</title><h1 align='center'>Environment Variables</h1></head>"`
    `strng+="<body>"`
    `strng+="<table border=1>"`
    `for x,y in os.environ.items():`
        `strng+="<tr><td>{}</td><td>{}</td></tr>".format(x,y)`
    `strng+="</table>"`
    `strng+="</body>"`
    `strng+="</html>"`
        
    `return strng`


`#interactive route`
`@app.route('/wisher/<a>/<b>')`
`def wisher(a,b):`
    `return "<head><h1 align='center'> Sum of {} + {} = {}</h1></head>".format(a,b,str(int(a)+int(b)))`