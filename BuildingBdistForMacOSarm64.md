GitHub Actions are currently not available for the free tier for macOS arm64 architectures, so a manual build and upload is necessary.

## Step one: install CPython

If not already installed, go to https://www.python.org/downloads/macos/ and download a stable release (any supported version will work). This usually gets installed to `/usr/local/python3`

## Prepare a virtual environment
```bash
/usr/local/bin/python3 -venv /tmp/py311
source /tmp/py311/bin/activate
pip install --upgrade pip
pip install cibuildwheel twine
```