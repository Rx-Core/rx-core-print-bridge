# Rx Core print bridge

One static page, `printnode.html`, that passes a label from Rx Core to the Rx Core print server for the print route "Zebra via PrintNode".

Published with GitHub Pages: `https://rx-core.github.io/rx-core-print-bridge/printnode.html`

## Why the page exists

Rx Core runs inside a page that cannot connect to a server. When a person selects **Print**, Rx Core opens `printnode.html` in a new tab and sends the label to that tab by message. The tab sends the label to the print server.

## What `printnode.html` does

- It accepts a job only by message (`rxcore-print-job`). It never reads a job from the address.
- When the tab has an opener (`window.opener`), it accepts a job only from the opener. When the tab has no opener, it accepts a job from the window that sends it, because it cannot check the sender. Rx Core in Claude opens the tab with no opener (owner test in Safari, 2026-11-24). In that case the control is the print token: the print server refuses a job that does not carry the correct token.
- It confirms receipt to the window that sent the job (`rxcore-job-received`), and it sends the result (`rxcore-print-result`) to that window only.
- The job carries a print token. The page sends the label and the token to the Rx Core print server (an AWS Lambda function, `ENDPOINT` in the page). The server holds the PrintNode API key; this page never sees it.
- It asks the server for the PrintNode job state for up to 20 seconds and reports the result to Rx Core. "Delivered to the print queue" means PrintNode state `done`.
- Design and setup: `docs/printnode.md` in the `Rx-Core/rx-core` repository.

## The copy that is tested

This repository has no tests. The tests of `Rx-Core/rx-core` use a copy of this page: `tests/fixtures/printnode-bridge.html`. When you change `printnode.html`, make the same change in that copy, and run the tests of `rx-core`.

## History

- 2026-12-03: `index.html` was removed (owner decision). It was the page of the print route "Zebra via print bridge", which sent a label to Zebra Browser Print on the same computer. Rx Core removed that route on 2026-12-03 (decision LP-B in `OPEN-DECISIONS.md` of `Rx-Core/rx-core`), so no program used the page. The address `https://rx-core.github.io/rx-core-print-bridge/` (with no file name) now gives "page not found".
