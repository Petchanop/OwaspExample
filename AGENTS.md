# Repository Guidelines

## Project Purpose

Teach one OWASP concept per lesson and cite the relevant OWASP guidance. Pair unsafe and safe code for the same task. Show both outcomes for the same simulated attack side by side and explain the vulnerability and mitigation.

Start with a simulated resource ownership check in Go. Verify it in both clients, then port it to the other four backends. Complete and verify each lesson across all five backends and both clients before starting the next. [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html#validate-the-permissions-on-every-request)

## Architecture and Project Structure

Build desktop clients for Linux, macOS, and Windows with TypeScript and Tauri in `frontend/tauri/` and Dart and Flutter in `frontend/flutter/`. Run separate Go, Python, TypeScript, C#, and Java backends in `backend/<language>/`. Keep lessons and APIs accessible anonymously.

Use a shared API contract so clients can discover available lessons and languages. Each client calls the selected backend for the paired code, explanation, and expected outcomes.

Follow Clean Architecture in each backend. Keep domain rules and use cases independent of frameworks. Put HTTP handling and integrations in adapters with dependencies pointing inward.

## Frontend Design

Make topic navigation and language switching easy. Keep the comparison central and use original visuals. Draw on topic navigation and step-by-step lessons from these references. [Designed to Scale](https://designedtoscale.app/) · [Algo Lab](https://byte-sized-algorithms.vercel.app/)

## Build, Run, and Test

Build and run backends in Docker without a database. Use in-memory fixtures as needed. Document prerequisites, Docker commands, test commands, and lesson locations in each backend's README.

Store unsafe snippets as text outside executable source paths. Generate their outcomes through simulation. Verify both outcomes in every backend. Test that both clients label the outcomes correctly and render unsafe snippets and output literally, including markup characters. Reuse scenarios across languages.

## Coding Style

Follow each language's idioms and configured formatter. Group code, explanations, and tests by concept. Use kebab-case concept directory names and consistent scenario names.

## Commits and Pull Requests

Keep commits focused. In each pull request, identify the concept and languages, summarize the mitigation, and list verification steps. Include screenshots for visible frontend changes.
