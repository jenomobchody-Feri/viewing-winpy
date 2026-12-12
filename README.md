# property viewing check for Windows Python

A small Windows Python project (Python) for this. Verifies a prospect before an unaccompanied viewing.

The prospect verifies a selfie in the app, which unlocks the smart lock for the slot.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Related

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Only tested on the hardware I had around, so your mileage may vary.
