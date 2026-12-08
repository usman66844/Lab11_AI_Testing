# Lab 11 - Claude-Assisted Test Design, Documentation, Automation and CI/CD

This is a starter project. It contains a Postman collection, Newman setup, sample test-design notes, a defect-report exercise, Claude prompts, and a GitHub Actions workflow.

## Requirements
- Node.js 20 or later (LTS recommended)
- npm
- Postman (optional for importing and inspecting the collection)
- Git and a GitHub account for CI

## Run locally
Open a terminal in this folder and run:

```bash
npm install
npm test
```

The collection calls the public Postman Echo service, so an internet connection is required. A successful local run is not guaranteed if the service or network is unavailable.

## Inspect in Postman
1. Open Postman.
2. Select Import.
3. Import `collection.json`.
4. Run the collection and inspect the request and test results.

## GitHub Actions
1. Create a GitHub repository.
2. Add and push the project files to `main` (or `master`).
3. Open the repository's Actions tab.
4. Open the `Lab 11 API Automation Tests` workflow.
5. Save a screenshot and the actual run URL after it succeeds.

The workflow runs `npm ci` and `npm test` on pushes and pull requests.

## Important
- The API calls use a public demo service and sanitized sample data.
- Do not add real credentials, tokens, private user data, or production endpoints.
- Review all AI-generated content and code yourself.
- Do not claim a successful test or CI run until you have actually executed it.
- Update `AI-Review-Record.md` with your actual Claude review, human corrections, and evidence.
