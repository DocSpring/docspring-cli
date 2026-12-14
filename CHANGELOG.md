### 1.4.0 [December 14, 2026]

- Fix: a field's `shape_border_color` can be null. A shape whose border was cleared in the template editor, which is
  drawn with no border, was listed with the default blue border color (`4A90E2`). `docspring templates fields update`,
  `docspring templates fields add` and a submission's field overrides take null to clear it.
- XFA Forms (templates filled as Adobe Acrobat Reader fills them): `docspring templates upload` makes one from a PDF
  holding a dynamic XFA form, and `docspring templates create` with `"template_type": "xfa_form"` from a static one.
- New: `docspring submissions cancel` cancels a submission's signature requests before everyone has signed, and
  `docspring signature-requests send` emails a signer their signing link again.

### 1.3.0 [December 8, 2026]

- New: `docspring slack-notifications` manages your account's Slack notifications, which post to a Slack channel when
  a submission fails, a document is generated or someone signs, and `docspring templates slack-notifications` manages
  one template's and its changes to the account's. Both have `send-test-message`. See
  [Slack notifications](https://docspring.com/docs/template-editor/slack-notifications/).

### 1.2.0 [December 4, 2026]

- New: `docspring jobs`, the PDF tools, which run on files you send, with no template. `jobs split-pdf`,
  `extract-pages`, `rotate-pages`, `encrypt-pdf`, `decrypt-pdf`, `watermark-pdf`, `add-page-numbers`, `compress-pdf`,
  `flatten-pdf`, `pdf-to-images`, `images-to-pdf` and `pdf-to-text` each start a job on a PDF (or images).
  `jobs html-to-pdf` and `jobs markdown-to-pdf` convert HTML or Markdown to a PDF. `jobs get` reads a job and the links
  to its files, `jobs list` lists your jobs and `jobs delete` deletes one and its files. See
  [PDF Tools API](https://docspring.com/docs/api-guide/pdf-tools/).
- `docspring support watch` waits on when reading the ticket fails after it changes (the API was being deployed, or the
  connection dropped), and reads it again, as it does when the ticket's watch URL fails. Before, the command ended.

### 1.1.0 [November 18, 2026]

- New: `docspring support`, for AI agents that use the CLI and for you. `support ask` puts a question to DocSpring's
  AI help, which answers from the documentation, and `support get-answer` reads an answer again. `support send-feedback` tells us what got in the way.
  `support open-ticket` opens a ticket that a person on our team answers, with `support list-tickets`,
  `support get-ticket` and `support reply` to follow it, and `support watch` waits until the team replies, then prints
  the ticket. See [Support for AI agents](https://docspring.com/docs/api-guide/support-for-ai-agents/).

### 1.0.1 [November 3, 2026]

- A profile's credentials only go to the server it was saved for. A command that uses a profile with `--region` or
  `--host` for another server now fails instead of sending them there.
- A command that runs while you log in to the same profile again, on another server, uses the profile's old server and
  old login, or both new ones. Before, it could send the new login's token to the old server.
- `docspring login` without `--region` or `--host` uses `DOCSPRING_REGION` or `DOCSPRING_HOST` for a new profile, as
  commands do with an API token in the environment.
- Logging in again to a `--host` profile uses the `--issuer` its last login was given.
- A profile saved by a newer version of the CLI no longer stops your other profiles from working, and saving another
  profile keeps it.
- `docspring submit` and `docspring submissions download` check each file's size as well as its SHA-256 checksum, so a
  file the API lists without a checksum (an audit trail made before September 2024) is checked too.

### 1.0.0 [November 3, 2026]

- The first release of the DocSpring CLI: a `docspring` command for every operation in DocSpring's API v2, such as
  `docspring templates list` and `docspring submissions create`, with `--json` output for scripts and AI agents.
- `docspring login` logs in with your browser, and `docspring login --with-token` saves an API token. Profiles keep
  more than one account or region (`--profile`), and the tokens are kept in your system's keychain. Commands also read
  `DOCSPRING_TOKEN_ID` and `DOCSPRING_TOKEN_SECRET`, for CI.
- `docspring submit` fills in a template and saves the PDF, or a Word template's Word document, and
  `docspring submissions download` saves a submission's PDF, Word document, audit trail or preview.
- `docspring templates model-code --check` exits with status 5 when a file of generated types is out of date with its
  template, for CI.
- `--all` gets every page of a list and prints all the items as one list.
- `docspring exports download` saves the account export that DocSpring support sends when you ask for a copy of your
  account's data.
- Request bodies are checked against the API's schemas before they're sent, so a mistyped property name fails with the
  same details as the API's 422 response.
- Install it with Homebrew (`brew install docspring/tap/docspring`), the shell or PowerShell installer,
  `cargo install --locked docspring-cli`, or the `DocSpring/docspring-cli` GitHub Action. `docspring update` updates an
  install from the installers.
