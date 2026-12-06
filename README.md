# screen-recording-to-sop-phi-safe

A Claude skill that turns narrated screen recordings into step by step SOPs and short training videos, for workplaces where the screen shows protected data (health, legal, insurance, finance).

What makes it different from a plain "video to docs" flow:

- **Swap, never blur.** Personal data on screenshots is replaced with one consistent fake set, so the reader still sees what belongs in each field.
- **A list of zones that are easy to miss**: list rows beyond the first two, free text fields, mail previews, window titles, the logged in user, notifications.
- **Two automatic scans plus an independent check** of every frame before anything is built. A frame that was not opened counts as not checked.
- **Text follows the frame.** Step text is compared with the screenshot item by item.

![Blur versus swap on an invented screen](docs/blur-vs-swap.png)

## Install

- **Claude Code:** copy the `screen-recording-to-sop` folder to `~/.claude/skills/` (for all projects) or to `.claude/skills/` inside one project.
- **Claude app:** zip the `screen-recording-to-sop` folder and upload the zip as a skill in the app settings.

Then ask Claude to turn a screen recording into a SOP; the skill is picked up by its description.

## What is in the repository

- `screen-recording-to-sop/SKILL.md`: the method.
- `templates/qa.md`: the per frame check table the skill writes to `build/qa.md`.
- `templates/mistakes-log.md`: the log the skill reads before each new SOP.
- `docs/blur-vs-swap.png`: the example above, drawn by a script, with invented data.

## What you need

- ffmpeg, Python with Pillow, tesseract
- a local PII scanner such as Microsoft Presidio (optional but advised)
- a transcription tool and a text to speech tool that your organisation has approved for this data

The skill describes the method. Build scripts are not included: they depend on your software and templates.

## Important

- This repository contains no recordings, screenshots or data from any organisation. All names and numbers in the skill are invented.
- The skill lowers the risk of exposing personal data. It does not make a process compliant with HIPAA, GDPR or any other privacy law. Your organisation's privacy officer decides what may be recorded, where it is stored and what may be published.
- Keep raw recordings out of this or any other repository.

## Need help putting this to work

I set this method up for a clinic: recordings of staff, SOPs in two languages, training videos and a knowledge base, with every frame checked before it was published. If you want the same for your practice or office, or have a question about the method, message me on [LinkedIn](https://www.linkedin.com/in/georgy-azgarov/). For questions about the skill itself, [open an issue](https://github.com/georgyaz/screen-recording-to-sop-phi-safe/issues/new).

## License

MIT. See LICENSE.
