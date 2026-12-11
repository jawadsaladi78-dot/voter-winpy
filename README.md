# Registration liveness (Windows Python)

Checks that someone registering online is physically in front of the camera. This is the Windows Python version, written in Python.

A short live capture, then a liveness verdict. Printed photos and screen replays should fail.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

Fixes and questions are welcome. Open an issue if something breaks.
