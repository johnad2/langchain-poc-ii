# LangChain PoC II

This repository is a hybrid TypeScript + Python Playwright proof of concept.

## Setup

1. Create and activate a Python virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install Python dependencies:
   ```powershell
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```
3. Install node dependencies:
   ```powershell
   npm install
   ```
4. Run Playwright tests:
   ```powershell
   npm test
   ```

## Structure

- `src/` - TypeScript source and helpers
- `tests/` - Playwright tests for both TS and Python
- `requirements.txt` - Python dependencies
- `playwright.config.ts` - Playwright test configuration
