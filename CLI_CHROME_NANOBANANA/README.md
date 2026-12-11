# Infographic CLI

This workspace includes a small CLI script to generate a PNG infographic from a Markdown summary using the Gemini Image API (Nano Banana Pro model).

## Setup

1. Set your API key in `.env`:

```
GEMINI_API_KEY=your_api_key_here
```

2. Install Node.js (LTS recommended).

## Run from PowerShell

From the repository root, change to the CLI directory so the script can find its `.env` file. Pass the path to a summary included in the repository.

```powershell
cd CLI_CHROME_NANOBANANA
node scripts/generate-ghibli-infographic.mjs --input files/nietzsche-ui-mal/nietzsche-ui-mal-summary-middle-school.md --output nietzsche-summary.png --style ghibli
```

This example saves the PNG to `output/nietzsche-ui-mal-summary-middle-school-ghibli/nietzsche-summary.png`. The script also copies the input Markdown to the corresponding folder under `files/`.

## Options

- `--input`, `-i`: Path to the Markdown summary.
- `--output`, `-o`: Output PNG filename. The script uses the filename portion and chooses the folder from the input name and style.
- `--title`: Title shown in the infographic.
- `--style`: Visual style string (e.g., `ghibli`).
- `--model`: Gemini image model (default: `gemini-3-pro-image-preview`).
- `--width`: Image width in pixels.
- `--height`: Image height in pixels.
- `--lang`: Language label for the prompt (default: `Korean`).
