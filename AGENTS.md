# AniList–MAL Sync development

- Start in `src/anilist_mal_sync/`. Trace decisions in `sync_engine.py`, orchestration in `sync_service.py` and service-specific behavior in the two clients. Keep dashboard and CLI behavior consistent.
- For sync changes, test both directions, missing fields, partial API failures and a second run with the same inputs. Assert which writes were proposed or skipped. Use mocked clients for regression tests. Live account writes require explicit authorization.
- Install with `python -m pip install -e ".[dev]"` in a virtual environment. Start with `pytest tests/test_sync_engine.py tests/test_sync_pipeline.py` for sync work or `pytest tests/test_web.py` for dashboard changes. Run `pytest tests/` for cross-cutting changes.
- Check `config.example.yaml`, `docker-compose.yml` and `anilist-mal-sync.xml` when changing exposed settings. Keep tokens and real account exports out of fixtures.
