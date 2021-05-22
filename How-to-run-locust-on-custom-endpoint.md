1. Prefix the the endpoint to all `@app.route` definitions in `locust/web.py` file & also change as follows (where /locust is new endpoint)
   
   `app = Flask(__name__, static_url_path='/locust')`

2. Change the entries of static content location in file `locust/templates/index.html`.

   Eg: `<link rel="shortcut icon" href="{{ url_for('static', filename='img/favicon.ico') }}" type="image/x-icon"/>`


