# ID reader Python example: loan applicant selfie

Checks the applicant during an online loan form. This is the ID reader Python version, written in Python.

The applicant records a short selfie. Scores go into the application record next to the document checks.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Feel free to copy any of this into your own project.
