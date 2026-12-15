\# Quick Notes



Quick Notes is a simple web application that allows users to write and save notes easily.



!\[Screenshot](screenshot.png)



\## Built with



\- Python

\- Flask

\- SQLite

\- HTML

\- CSS

\- JavaScript



\## Run it on your computer



Requirements: Python 3.10 or newer.



\### Windows



```bash

python -m venv .venv

.venv\\\\Scripts\\\\python -m pip install -r requirements.txt

.venv\\\\Scripts\\\\python app.py

```



Open: http://127.0.0.1:5000



\## API



| Method | Path | Description |

|---|---|---|

| GET | `/notes` | Get all saved notes |

| POST | `/notes` | Save a new note |



\## How I tested it



I tested the application using `python check\\\_notes.py`.



\- 7 tests passed, 0 failed.

\- After restarting the server, 2 tests passed, 0 failed.

\- Saved notes were available after restarting the server.



\## Project structure



```text

Quick-Notes/

\&#x20;   app.py

\&#x20;   check\\\_notes.py

\&#x20;   requirements.txt

\&#x20;   notes.db

\&#x20;   static/

\&#x20;       index.html

\&#x20;       app.js

\&#x20;       style.css

```



\## What I learned



\- Creating a web application using Flask.

\- Building GET and POST API routes.

\- Saving data using SQLite.

\- Connecting HTML, CSS and JavaScript.

\- Testing API functionality.



\## Credits



Created by me as a beginner project for learning Python Flask and web development.

