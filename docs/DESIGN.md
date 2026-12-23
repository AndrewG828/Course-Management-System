# Design

- `app.py`: Flask routes under `/api/`, returning JSON.
- `db.py`: SQLAlchemy models `Course`, `User`, `Assignment`, `Submission`, with separate student and instructor join tables.
- SQLite at `instance/cms.db`; submission files go to the `cmssubmissionfiles` S3 bucket, configured through `.env`.
- `dockerfile` and `docker-compose.yml` map host port 80 to app port 8000.
- No authentication is implemented.
