# Product Team Sync → Google Doc

Python/Colab notebook that converts the provided markdown meeting notes into a fully formatted Google Doc with headings, nested bullets, checkboxes, and styled mentions.

## Setup
- Enable the Google Docs API for your Google account/project.
- Open the notebook `meeting_to_google_doc.ipynb` in Google Colab (File → Upload notebook).
- Dependencies are installed in the first cell: `google-api-python-client`, `google-auth`, `google-auth-oauthlib`, `google-auth-httplib2`.

## Running in Colab
1. Ensure `meeting_notes.md` is alongside the notebook (pre-populated with the sample notes; replace with your own if desired).
2. Run the install cell to pull dependencies.
3. Run the import/auth cell and follow the Google sign-in prompt when asked.
4. Run the helper/functions cell to prepare the formatter.
5. Run the final cell to create the doc. The output prints a link like `https://docs.google.com/document/d/<doc_id>/edit`.

## What it does
- Reads the markdown meeting notes from `meeting_notes.md` (easy to swap for another file).
- Creates a new Google Doc via the Google Docs API (https://developers.google.com/docs/api).
- Applies Heading 1/2/3 styles to the title and sub-sections.
- Preserves nested bullets, converts `- [ ]` items into Google Docs checkboxes, and bolds/colorizes `@mentions`.
- Styles footer metadata separately for easy scanning.

## Common errors and fixes
- Auth errors (`DefaultCredentialsError`/`RefreshError`): ensure Docs API is enabled for your account/project and grant the scope `https://www.googleapis.com/auth/documents` during Colab auth.
- File errors (`FileNotFoundError`, `ValueError` for empty file): confirm `meeting_notes.md` exists in the folder alongside the notebook and is not empty.
- Google Docs API errors (`HttpError` 400/403): verify API is enabled, scopes granted, and retry; if rate limited, wait and rerun.
- Transport warnings about `httplib2` timeouts: benign in Colab; can be ignored.

## Parsing behavior (markdown → Google Doc)
- Headings: lines starting with `#`, `##`, or `###` map to Google Docs `Heading 1/2/3`. Deeper levels (`####` and beyond) are treated as normal text today.
- Bullets: any `-`, `*`, `+`, or numbered `1.` lists are rendered as unordered bullets; indentation is derived from leading spaces (2 spaces per level; tabs count as 4 spaces).
- Checkboxes: `- [ ] Task` becomes a Google Docs checkbox list item.
- Paragraphs: all other lines become paragraphs.
- Footer: lines after a standalone `---` are rendered with a muted/italic style.
- Mentions: `@name` text is bolded and colored for visibility (no tagging semantics).

Notes/limits: This is a lightweight markdown-to-Docs mapper, not a full markdown engine. It does not currently handle bold/italic/links/code spans, images, or numbered-list semantics beyond rendering them as bullets. Extend `parse_markdown` and `DocBuilder` if you need richer markdown coverage.
