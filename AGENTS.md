# AGENTS.md

## What this is

This repository is a fork of `D-Ogi/WatermarkRemover-AI`, kept under the `essentialols` account. The project is a Python tool that detects watermarks in images and videos with the Florence-2 vision model and fills the detected regions with LaMa inpainting (through the `iopaint` package). It has a command-line entry point (`remwm.py`) and a PyWebview desktop GUI (`remwmgui.py` plus the HTML/JS front end in `ui/`).

`README.md`, `LICENSE` (MIT, copyright D-Ogi), `CODE_OF_CONDUCT.md` and the issue template come from upstream and apply unchanged. Do not rewrite them in this fork. The clone URLs in the README point at upstream, not at this copy.

## What differs from upstream

As far as this repository's own branch and commit list show:

- `main` is the only branch. There are no tags and no releases.
- `main` is upstream history up to the merge of upstream pull request #63 (2026-02-14) plus one commit by the owner: `78be030`, "Add MPS (Apple Silicon) device support and fix float32 dtype for Florence-2" (2026-05-02).
- That commit changes `remwm.py` in two places (preview mode and normal mode): the device is now `cuda`, else `mps` when `torch.backends.mps.is_available()`, else `cpu` (before: `cuda` else `cpu`), and Florence-2 is loaded with `torch_dtype=torch.float32`.
- The same commit converts `utils.py` from CRLF to LF line endings with no content change.

Nothing from upstream newer than 2026-02-14 is in this copy. GitHub's fork metadata for this repository showed upstream pushes after that date (read on 2026-12-16), so expect this copy to be behind. No comparison against upstream was made for this file.

## Commands

There is no package manifest, Makefile, test suite, linter configuration or CI workflow. These are the commands that exist.

Setup. Both scripts are interactive (they ask "Are you in China? (y/n)" to pick mirrors and "Launch now? (y/n)" at the end) and download Python packages plus two models (LaMa, about 196 MB, and Florence-2, about 1.5 GB, by the scripts' own messages).

- Linux/macOS: `./setup.sh`. Needs Python 3.10 or newer. Creates `venv/`, installs PyTorch (with the CUDA 12.4 wheel index when `nvidia-smi` is found on Linux, plain PyPI otherwise and on macOS), the other packages, `iopaint` with `--no-deps`, then `pydantic typer einops omegaconf easydict yacs`. Downloads `big-lama.pt` into `~/.cache/torch/hub/checkpoints/` and the `florence-community/Florence-2-large` snapshot from Hugging Face.
- Windows: `.\setup.ps1` or `setup.bat`. Downloads embedded Python 3.12.7 into `python/`, installs from `requirements.txt` with `--use-deprecated=legacy-resolver`, then `iopaint` and the models as above.

Run.

- GUI: `./run.sh` (activates `venv/`, runs `python remwmgui.py`) or `run.bat` (runs `python\pythonw.exe remwmgui.py`).
- CLI: `python remwm.py INPUT_PATH [OUTPUT_PATH] [options]`. `INPUT_PATH` must exist and may be a file or a directory. Options declared in `remwm.py`: `--preview`, `--overwrite`, `--transparent`, `--max-bbox-percent` (default 10.0), `--force-format` (`PNG`, `WEBP`, `JPG`, `MP4`, `AVI`), `--detection-prompt` (default `watermark`), `--detection-skip` (1 to 10, default 1), `--fade-in` and `--fade-out` (seconds, default 0.0).

Tests, lint, build, deploy: none exist.

## Layout

- `remwm.py`: the CLI and all processing. Florence-2 detection (`identify`, `get_watermark_mask`, `detect_only`), LaMa inpainting (`load_lama_model`, `process_image_with_lama`), single-pass and two-pass video processing (`process_video`, `process_video_two_pass`), per-file dispatch (`handle_one`) and the `click` command `main`.
- `remwmgui.py`: the PyWebview window and the `Api` class exposed to JavaScript (`get_config`, `save_config`, `browse_file`, `browse_folder`, `get_static_info`, `get_dynamic_info`, `start_processing`, `stop_processing`, `preview_detection`, `debug_log`).
- `ui/index.html`: the whole front end in one file (Tailwind and Alpine.js from CDNs, inline script with the `brainrotApp()` Alpine component).
- `ui/config.json`: UI version string, list of themes, list of languages.
- `ui/lang/*.json`: translations (`brainrot`, `en`, `fr`, `zh`, `jp`, `br`). All six currently have the same key set.
- `ui/themes.css`: `body.theme-<id>` rules for every theme except `brainrot`, which is the base styling with no theme class.
- `utils.py`: helper functions that nothing in the repo imports (see gotchas).
- `requirements.txt`: used by the Windows setup scripts only.
- `setup.sh`, `setup.bat`, `setup.ps1`, `run.sh`, `run.bat`: install and launch scripts.
- `assets/`: README screenshot and two demo video clips (binary, about 9.5 MB together).

## How the parts talk to each other

- The GUI does not import `remwm.py`. It runs `[sys.executable, 'remwm.py', ...]` as a subprocess with the repository directory as working directory and `PYTHONUNBUFFERED=1`.
- Progress protocol: the CLI prints lines containing `overall_progress:<number>`; `remwmgui.py` parses that substring and calls the JavaScript function `updateProgress`. Every output line is also sent to `addLog`, and `processingComplete` is called at the end. Changing those print formats or function names means changing both sides.
- Preview protocol: `remwm.py INPUT --preview` prints one JSON object on a single line (base64 PNG with boxes drawn, plus the detections). The GUI takes the first stdout line that starts with `{` and gives the subprocess 120 seconds.
- GUI settings are saved to `ui.yml` in the repository root (git-ignored; it holds local paths).
- Adding a language: add `ui/lang/<id>.json` with the same keys and an entry in `ui/config.json`. Adding a theme: add `body.theme-<id>` rules in `ui/themes.css`, an entry in `ui/config.json`, and the class name in the `themes` array inside `switchTheme()` in `ui/index.html`.

## Conventions

- Line endings follow `.gitattributes`: `*.py` and `*.sh` are LF, `*.bat` and `*.ps1` are CRLF. `README.md`, `LICENSE` and `CODE_OF_CONDUCT.md` are CRLF in the tree. Keep each file's existing endings so a small edit does not become a whole-file diff.
- Keep changes in this fork small and separate from unrelated cleanup, so they stay easy to carry across an upstream sync.

## Never commit

All of these are in `.gitignore`: `ui.yml`, `venv/`, `python/`, model weights (`*.pt`, `*.pth`, `*.ckpt`, `*.safetensors`), `.cache/`, `huggingface/`, `*.log`. Also do not commit the stray files described in the first gotcha below.

## Gotchas found by reading the code (nothing was run)

- `setup.sh` passes version specifiers such as `torch>=2.4.0`, `torchvision>=0.19.0`, `transformers>=4.50.0`, `diffusers>=0.30.0` and `pywebview>=4.0` to `pip install` without quotes. In bash an unquoted `>` is an output redirection, so those minimum versions are not passed to pip and files named `=2.4.0`, `=0.19.0`, `=4.50.0`, `=0.30.0` and `=4.0` would be created in the working directory. They are not git-ignored.
- The MPS change is in `remwm.py` only. The GUI status check in `remwmgui.py` (`get_static_info`) asks only `torch.cuda.is_available()`, so on Apple Silicon the GUI reports CPU mode even when the CLI subprocess selects `mps`. The same device string is passed to `ModelManager(name="lama", device=device)` for LaMa.
- `utils.py` is not imported anywhere. It imports `matplotlib`, which no setup script installs, and its `run_example` calls `.cuda()` directly.
- `remwm.py` imports `huggingface_hub` and `iopaint`; neither is listed in `requirements.txt`. The setup scripts install `iopaint` separately; none of them installs `huggingface_hub` explicitly.
- `requirements.txt` hardwires the CUDA 12.4 PyTorch index and lists `PyGObject` and `qtpy`. `setup.sh` does not read `requirements.txt` and has its own package list, so the two lists can drift.
- Directory (batch) input only picks up `*.[jp][pn]g`, `*.webp`, `*.mp4`, `*.avi`, `*.mov` and `*.mkv` (preview on a directory leaves out `*.mkv`). `.jpeg`, `.bmp`, `.flv`, `.wmv` and `.webm` are accepted as single files by `is_video_file` or the GUI file dialog but are not matched in a folder.
- In `handle_one`, `JPG` is mapped to `JPEG` before the check that falls back to PNG when `--transparent` is combined with JPG, so that check compares against a value it can no longer see.
- Video output is written with OpenCV (`mp4v` or `XVID`) to a temporary file and then muxed with the original audio by calling `ffmpeg`. Without `ffmpeg` on `PATH` the output has no audio. `--transparent` on a video paints the region white; the GUI switches transparent mode off for video input.
- Defaults differ between entry points: `--max-bbox-percent` defaults to 10 in the CLI, while the GUI defaults to 15 and always passes its value.
- If the LaMa model is missing at run time, `remwm.py` falls back to `python -m iopaint download --model lama`. The setup scripts instead download `big-lama.pt` directly, with a comment that this avoids the iopaint CLI's dependency on `fastapi`, which the scripts do not install. The error message for a failed fallback shows the Windows path `python\python.exe`.
- On startup `remwmgui.py` prints the raw contents of `ui.yml` (local paths) to stdout as debug output.
- `ui/index.html` loads Tailwind, Alpine.js 3.13.3 and Google Fonts from CDNs, and `ui/themes.css` references images and a cursor on third-party hosts, so the GUI needs network access to render as designed.

## Not without the owner

- Pushing to this public fork, opening pull requests or issues against upstream, or syncing, merging or rebasing onto upstream.
- Running the setup scripts or the tool itself: they download Python packages and about 1.7 GB of models, write to `~/.cache`, and on Windows download a Python runtime into the repository directory.
- Editing upstream's `README.md`, `LICENSE` or `CODE_OF_CONDUCT.md`.
