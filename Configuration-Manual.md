# Configuration
## Front End Configuration
Go to `relink/frontend`, and run following commands:
```
npm install
```

## Back End Configuration
In case you don't have required Python libraries, run this:
```
pip install -r /path/to/requirements.txt
```
Go to `relink/backend` and run following commands:
```
python manage.py makemigrations
python manage.py migrate
```

## Chat Service Configuration
Install MongoDB beforehand. And make sure it is running before deploying.
Make sure you have **Nodemon** installed globally for your Node.js (**Nodemon** is not necessary for production, but it really helps debugging and developing).
Go to `relink/chat_service`, and run following commands:
```
npm install
```

# Deployment
For deployment, run ```npm start``` in both `relink/frontend` and `relink/chat_service`. And run `python manage.py runserver` in `relink/backend`.

## Alternative

There is a script to help you manage three servers together, but its security is not guaranteed. Run `sh main.sh` to start all three servers, and send `SIGINT` from keyboard to stop them.
