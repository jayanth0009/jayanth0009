# Jayanth Kandala

Operations intern at Inlane, a driving-classes company. I build the tooling that makes that work repeatable: customer follow-up queues, payment reminders, document renewal tracking.

## What I work on

- **Follow-up and reminder tooling.** Python services that decide who needs a message, send each one once, and keep an audit trail of why.
- **Test automation.** Selenium in C#, and a Playwright runner that takes a check written in plain English and drives the browser.
- **Web apps.** Flask and FastAPI backends, React Native and React front ends.

## Stack

Python (FastAPI, Flask, SQLite, pytest) · C# + Selenium · Playwright · TypeScript / React Native · Node.js + Express · MongoDB · Activepieces

## Repos worth opening

- [followup-engine](https://github.com/jayanth0009/followup-engine) - rule-based customer follow-up engine. Picks the next action per customer, claims each message in SQLite so a rerun or a second operator cannot send it twice, and logs every decision. Python, 47 tests.
- [task2-plain-english-browser-test](https://github.com/jayanth0009/task2-plain-english-browser-test) - LLM-guided Playwright CLI that turns a test case written in everyday language into browser actions, one step at a time.
- [task1-selenium-csharp](https://github.com/jayanth0009/task1-selenium-csharp) - form automation that finds fields by their accessible labels instead of ids, so reordering or renaming the markup does not break it. C#.
- [document-expiry-renewal-tracker](https://github.com/jayanth0009/document-expiry-renewal-tracker) - an Activepieces flow that reads a Drive folder of contracts and policies, extracts expiry dates, and emails reminders 60, 30 and 7 days before they lapse.
- [Orbit-Tasks](https://github.com/jayanth0009/Orbit-Tasks) - React Native to-do app with a Node.js + Express + MongoDB backend, JWT auth and priority scoring.
