# Coast Requests

[Portfolio case study](https://jamieparr.dev/projects/coast-internet-radio/)

[![Tests](https://github.com/JamieP-205/coast-requests/actions/workflows/test.yml/badge.svg)](https://github.com/JamieP-205/coast-requests/actions/workflows/test.yml)

A song request board built for [Coast Internet Radio](https://coastinternetradio.com)'s live shows. Requests from the website land in one list, oldest first, and the presenter taps **Played** as they go. It's now a public demo; the station takes requests through its website form while Jim is live.

When it was built, the station's requests arrived by email, which meant searching an inbox mid-show. The board puts each one in order instead, so nothing gets missed.

![The request board: three song requests waiting with a green Played button beside each, and one under Played recently.](docs/board.webp)

*The board, shown with sample requests.*

**[Try the demo board](https://coast-requests-demo.onrender.com)**: a separate copy with fictional requests, where each visitor gets their own board. It has no connection to the station, so it can't see real requests or listener details ([how the demo works](docs/demo.md)). It's on Render's free plan, so the first visit after 15 quiet minutes takes about a minute to start.

**Follow a request:** open the demo, choose **Try the listener form**, and enter a song with made-up listener details. Send it to your board, find the outlined request, then choose **Played**. **Not played yet** puts it back in the waiting list if you clicked by mistake.

[Watch the short walkthrough](https://jamieparr.dev/projects/coast-internet-radio/#request-walkthrough) · [What changed and how it was checked](docs/listener-walkthrough.md)

## How it works

When it's connected to the station's form:

```mermaid
flowchart LR
    listener["Listener"] -->|request form| forms["Netlify Forms<br/>coastinternetradio.com"]
    forms -->|email, as before| inbox["Station inbox"]
    forms -->|signed webhook| webhook["Flask app<br/>checks the signature"]
    webhook --> db[("SQLite<br/>song_requests")]
    db --> board["Request board"]
    jim["Jim, signed in"] -->|"Played / Not played yet"| board
```

1. A listener fills in the request form on coastinternetradio.com.
2. Netlify Forms emails it to the station, as before, and also sends it here as an outgoing webhook.
3. The app checks Netlify's signature, then stores the request in a SQLite database.
4. Jim signs in and sees what's waiting. The board checks for new requests every 20 seconds and reloads only when something has changed.

## Built with

Python, Flask, Flask-SQLAlchemy (SQLAlchemy 2), Jinja templates, PyJWT for checking Netlify's signature, and pytest. The demo is hosted on Render; the station's copy on PythonAnywhere is no longer running.

```
coast_requests/
  __init__.py   creates the app, security headers
  config.py     settings from environment variables
  models.py     the song_requests table
  webhook.py    receives and checks requests from Netlify
  auth.py       Jim's sign-in and CSRF protection for every form
  board.py      the list, Played, Not played yet and Remove
  cli.py        hash-password and add-sample-requests commands
tests/          pytest tests for each part
docs/           deploying to PythonAnywhere
```

## Running it locally

```
python -m venv .venv
.venv\Scripts\activate          (or: source .venv/bin/activate)
pip install -r requirements-dev.txt
copy .env.example .env          (then fill it in)
flask --app coast_requests hash-password
flask --app coast_requests add-sample-requests
flask --app coast_requests run
```

Put the hash from `hash-password` into `ADMIN_PASSWORD_HASH` in `.env` before running the app. `add-sample-requests` only works with `FLASK_DEBUG=1`, so it can't add made-up requests on the live server.

Deploying to PythonAnywhere is in [docs/deploying.md](docs/deploying.md).

## Tests

```
pytest
```

They cover the webhook signature, duplicate and unwanted submissions, sign-in, CSRF protection, marking requests played, escaping listeners' text, and UK times.

## Security

- Netlify signs every webhook. A request without a valid signature over its exact body is refused.
- Jim's password is stored only as a hash, in an environment variable.
- Every form has a CSRF token, and the session cookie is HttpOnly, Secure and SameSite=Lax.
- Listeners' text is escaped by Jinja, and a Content-Security-Policy only allows the app's own files.

## What I'd improve next

- Pause sign-in after several wrong passwords.
- Let Jim mark a request as "can't play this one" with a reason, instead of only removing it.
- Move to MySQL or PostgreSQL if more than one presenter starts using it.

## How I use AI on this project

I developed this in October 2026 with coding help from Claude Code. Codex later helped implement and check the demo’s listener form. The idea came from how Jim was handling requests during his shows. I set up the hosting on PythonAnywhere, connected the Coast website's request form to it with a Netlify webhook, and tested it. That copy is no longer running.
