# Configuration
## Front End Configuration
Go to `relink/frontend`, and run following commands:
```
npm install
```

## Back End Configuration
Make sure you have **Django** and **django-cors-headers** installed for your Python.

Go to `relink/backend` and run following commands:
```
python manage.py makemigrations
python manage.py migrate
```

## Chat Service Configuration
Install MongoDB beforehand.
Make sure you have **Nodemon** installed globally for your Node.js (**Nodemon** is not necessary for production, but it really helps debugging and developing).
Go to `relink/chat_service`, and run following commands:
```
npm install
```
