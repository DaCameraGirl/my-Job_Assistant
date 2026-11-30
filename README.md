# My Job Assistant

My Job Assistant is a static, browser-based personal toolkit with three
rating-support modules and two task-planning tools. It produces local,
rule-based suggestions and copyable text; it does not connect to or submit
ratings to TAG, TryRating, or another work platform.

**Status:** Personal prototype; not archived. The default branch's latest
commit is dated 2026-06-06, with no open pull requests as of 2026-11-30.
**Preview:** [GitHub Pages](https://dacameragirl.github.io/my-Job_Assistant/)
(the page and its local JavaScript/CSS assets returned HTTP 200 on 2026-11-30).
**Screenshots:** No screenshots or other rendered-image assets are checked in.

## Features

### Rating support

- **Text Response Evaluation** checks pasted transcripts for a set of
  hard-coded patterns, scores up to four candidate responses with simple
  deductions, and suggests an MCQ choice using word overlap.
- **Search Satisfaction** offers a rule-based grade preview and output text
  from selected flags, result-quality factors, and task context. It includes a
  TAG/TryRating selector and an Overall Preference Rating (OPR) comparison
  helper.
- **Broad Match** provides a checklist for Good/Acceptable/Bad judgments and
  heuristic hints for comparing a keyword with an expansion.

### Task tools

- **Task Triage** combines urgency, impact, and effort scores into a suggested
  priority bucket.
- **Release Gate** evaluates selected task-release reasons and whether a
  comment has been entered.

The app also cleans some hidden/zero-width content when pasting and provides
copy buttons for generated outputs. All outputs are suggestions from local
rules; they are not official grades, platform decisions, or a substitute for
current task instructions.

## Screenshots and supporting documents

No screenshot is currently available in the repository. The live preview link
is provided above, but this documentation review verified HTTP responses, not
the rendered interface in a browser.

The repository also contains dated companion notes:

- [Search Satisfaction notes](SEARCH_SATISFACTION_README.md)
- [Text Response Evaluation notes](TEXT_RESPONSE_EVALUATION_README.md)
- [TryRating onboarding notes](TRYRATING_ONBOARDING_README.md)
- [Web development LLM notes](WEB_LLM_README.md)

These are separate reference documents, not app features or linked runtime
dependencies. The three rating/onboarding notes identify themselves as May
2026; the web-development note has no displayed date. Verify platform-specific
guidance against current official instructions before relying on it.

## Technology and architecture

The app uses plain HTML, CSS, and browser JavaScript:

- `index.html` contains the five-module interface.
- `styles.css` provides the layout and styling.
- `app.js` implements tab navigation, local heuristic logic, output previews,
  clipboard helpers, and the task tools.

There is no package manager manifest, build step, backend, or external API
integration. The app does not save form inputs or results to browser storage.

## Requirements, installation, and usage

Use a modern browser with JavaScript enabled. No runtime, package installation,
or server is required for basic use.

```bash
git clone https://github.com/DaCameraGirl/my-Job_Assistant.git
cd my-Job_Assistant
```

Open `index.html` directly in a browser. Choose a module, enter or paste the
relevant task text, select the applicable options, and use its action button
to generate a suggestion. Use the Copy buttons to copy output. Clipboard
access depends on browser support and permissions; the app includes a fallback
for copying generated text.

## Testing and verification

There is no automated test suite, package test script, or CI workflow in the
repository. On 2026-11-30, `node --check app.js` passed. This checks JavaScript
syntax only; interactive behavior has not been browser-tested as part of this
documentation update.

## Security and privacy

The app's own source does not send entered text to a network endpoint or save
it in browser storage. Clipboard paste/copy features operate through the
browser. Avoid entering sensitive or confidential work data into an
unreviewed personal tool.

Generated output interpolates user-entered text into HTML in some views. Until
that rendering is made safe for untrusted input, use only trusted text and do
not treat the app as a security-reviewed product.

## Deployment

GitHub Pages is configured to publish the `master` branch from its repository
root. The published page is available at the preview link above. No automated
build or deployment workflow is present.

## Status and roadmap

No formal roadmap or planned features are documented. The features listed
above describe the current implementation; future work is not implied.

## License and attribution

The repository's [license](LICENSE) states that the software is proprietary
and all rights reserved. It names Angela Nelson as the copyright holder and
does not grant permission to use, modify, or redistribute the software.
