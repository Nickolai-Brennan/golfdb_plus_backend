# Independent deployment

Docker root: repository root. Health: `/health`. API version: `/api/v1` (existing developer contract). Configure DATA_OPS_API_TOKEN, DATA_OPS_DATABASE_URL and DATA_OPS_REGISTER_JSON privately in Render. Use read-only Neon credentials. Run `python -m unittest discover -s tests -v` and `python export_openapi.py` before deployment. Validate health, OpenAPI parity, unauthorized rejection and authenticated readiness before changing either client. Retain existing service for rollback. Customer APIs are not yet implemented.
