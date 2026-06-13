# YT Downloader (`vdl`) — Agent Guide

## Quick start

```bash
pip install -e .       # editable dev install (requires Python 3.10+, FFmpeg)
vdl --help             # CLI entrypoint
ruff check src/vdl/    # lint only (no formatter/typechecker configured)
pytest                 # test with --tb=short (from pyproject.toml)
python -m build        # build via hatchling
```

CI runs lint → test → build sequentially (`.github/workflows/ci.yml`). Uses `pip install .` (not `-e`).

## Architecture

```
src/vdl/
├── cli.py          # Typer CLI — the `vdl` command (primary entrypoint)
├── downloader.py   # Business logic: DownloadConfig, YouTubeDownloader, legacy CLI
└── __init__.py     # Exports YouTubeDownloader, DownloadConfig, main
tests/
├── conftest.py     # Fixtures, mock helpers, URL constants
├── test_cli.py     # CLI via typer.testing.CliRunner
└── test_downloader.py
```

Data flow: `vdl <URL>` → `cli.py:app()` → `YouTubeDownloader.process_url()` / `process_url_file()` → yt-dlp

## Non-obvious gotchas

- **`--mp3` / `--mp4` flags are accepted but ignored** — `download_video_and_audio()` always downloads both formats regardless. The flags are validated as mutually exclusive but never read by the core logic.
- **No `__main__.py`** — `python -m vdl` won't work. Use `vdl <url>` or `python src/vdl/downloader.py`.
- **Two CLI implementations** — `cli.py` (Typer, primary) vs `downloader.py` lines 755-854 (legacy `main()`/`CommandLineInterface`). Only `vdl` is the real entrypoint.
- **Dev deps are runtime deps** — pytest, ruff, pytest-cov, pytest-mock live in `[project.dependencies]`, not optional. They install with the package.
- **`process_url_file` returns `None`** (not `bool`), handles errors internally. `process_url` returns `bool`.
- **Quality filter syntax** supports custom expressions like `best[height>=1080]` beyond simple `best`/`worst`/resolution strings.
- **`_extract_quality_info` returns `"Unknown"` as string** for height/fps — type hint says `Tuple[str, str, int]` but isn't accurate.

## Commit conventions

Conventional commits: `feat:`, `fix:`, `docs:`, `ci:`, `chore:`.
