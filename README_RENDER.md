# Project AEGIS Render Deployment

This folder is a Render-ready copy of the Streamlit app.

## Local Run

```powershell
pip install -r requirements.txt
streamlit run app.py
```

## Render Deployment

1. Push this folder to a GitHub repository.
2. In Render, create a new Web Service from that repository.
3. Use these settings if Render does not read `render.yaml` automatically:
   - Runtime: Python
   - Build command: `pip install -r requirements.txt`
   - Start command: `streamlit run app.py --server.address=0.0.0.0 --server.port=$PORT --server.headless=true`
   - Environment variable: `PYTHON_VERSION=3.11.9`

The app must run as a web service, not a static site, because Streamlit serves a dynamic Python application.
