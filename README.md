# GolfDB+ Backend

Independent FastAPI service migrated from the Backstage repository. This
repository contains the API, protected read-only data operation and schedule
routes, OpenAPI contract, Dockerfile, and tests. There is no customer web
content to remove here; keep existing API contracts and access controls.

The deployed independent service is https://golfdb-plus-backend.onrender.com.
Existing frontend and Backstage configurations still use the legacy
golfdb-plus-fastapi-7vak.onrender.com service. Switch both clients only
after verifying liveness, authenticated readiness and read-only API parity.

Runtime credentials must be configured privately in Render, never committed.

```bash
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

## Full-stack verification

A push to `main` calls the shared [GolfDB+ integrated stack workflow](https://github.com/Nickolai-Brennan/golfdb_plus_backstage/actions/workflows/stack-ci.yml) using this repository's exact commit. You can also run **Verify integrated GolfDB+ stack** manually. For coordinated pre-merge revisions, use the central workflow's explicit frontend/backend ref inputs. This is a read-only test workflow, not a production deployment.
