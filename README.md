# Jayanth Kandala

Operations intern at Inlane, a driving-classes company. I build the tooling that makes that work repeatable: customer follow-up queues, payment reminders, document renewal tracking.

## What I work on

- **Follow-up and reminder tooling.** Python services that decide who needs a message, send each one once, and keep an audit trail of why.
- **Test automation.** Selenium in C#, and a Playwright runner that takes a check written in plain English and drives the browser.
- **Web apps.** Flask and FastAPI backends, React Native and React front ends.
- **Measurement.** An eval harness that scores a structured extraction task field by field and fails the build when accuracy drops, and SQL that turns an event log into funnel and retention numbers.

## Stack

Go · Python (FastAPI, Flask, SQLite, pytest) · SQL analytics · LLM evals and CI gates · C# + Selenium · Playwright · TypeScript / React Native · Node.js + Express · MongoDB · Activepieces

## Repos worth opening

- [loadprobe](https://github.com/jayanth0009/loadprobe) - load tests one endpoint and reports p50/p95/p99, throughput, errors and a latency histogram, with an error-rate gate for CI. Used it to find where my own webhook relay serialises: 27,707 requests at 2,769 rps, p95 7.8 ms, and the write path does not scale past four workers. Python.
- [webhook-relay](https://github.com/jayanth0009/webhook-relay) - verifies signed webhooks, deduplicates by event id, writes before answering, and retries delivery with backoff until it lands or goes to a dead-letter queue with a Retry button. Go, 26 tests.
- [a11y-check](https://github.com/jayanth0009/a11y-check) - checks HTML for nine accessibility mistakes, reports the file and line, and exits non-zero for a build step. The fixed example page produces zero findings by test. Python.
- [llm-extraction-evals](https://github.com/jayanth0009/llm-extraction-evals) - scores an invoice-field extractor field by field against 36 labelled emails, prints every failing field, and fails CI when accuracy drops against a saved baseline. Python, 34 tests, standard library only.
- [product-funnel-cohorts](https://github.com/jayanth0009/product-funnel-cohorts) - five SQL queries that turn an event log into a signup funnel, weekly cohort retention and time-to-activation percentiles, rendered as one HTML report. Python + SQLite.
- [followup-engine](https://github.com/jayanth0009/followup-engine) - rule-based customer follow-up engine. Picks the next action per customer, claims each message in SQLite so a rerun or a second operator cannot send it twice, and logs every decision. Python, 47 tests.
- [task2-plain-english-browser-test](https://github.com/jayanth0009/task2-plain-english-browser-test) - LLM-guided Playwright CLI that turns a test case written in everyday language into browser actions, one step at a time.
- [task1-selenium-csharp](https://github.com/jayanth0009/task1-selenium-csharp) - form automation that finds fields by their accessible labels instead of ids, so reordering or renaming the markup does not break it. C#.
- [document-expiry-renewal-tracker](https://github.com/jayanth0009/document-expiry-renewal-tracker) - an Activepieces flow that reads a Drive folder of contracts and policies, extracts expiry dates, and emails reminders 60, 30 and 7 days before they lapse.
- [Orbit-Tasks](https://github.com/jayanth0009/Orbit-Tasks) - React Native to-do app with a Node.js + Express + MongoDB backend, JWT auth and priority scoring.
