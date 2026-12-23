# SoloCEO Business Assistant

An Expo app and FastAPI backend that bring leads, invoices, proposals, and AI-assisted business workflows into one workspace.

## Run locally

Use the example configuration files to set up the services you plan to run. [`backend/.env.example`](backend/.env.example), [`mobile/.env.example`](mobile/.env.example).

With Node.js installed, run the following from `mobile/`.

```shell
npm ci
npm run start
```

From `backend/`, start the FastAPI service. Install the dependencies declared in the repository before starting the service.

```shell
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

## Project files

- [`backend`](backend)
- [`mobile`](mobile)
