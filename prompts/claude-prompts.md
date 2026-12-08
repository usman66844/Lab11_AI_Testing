# Claude prompts for Lab 11

Use sanitized lab data only. Save screenshots of your actual Claude interaction separately.

## Prompt 1 - Test design
Act as a professional Software Test Engineer.

Analyze this source:
"Postman Echo GET /get returns request query parameters in its JSON response. POST /post returns the submitted request data in its JSON response."

Create test ideas covering positive, negative, boundary (where meaningful), and exploratory testing. For every case provide ID, scenario, preconditions, steps, data, expected result, and test type.

Do not invent undocumented service behavior, status codes, error messages, authentication rules, or limits. Mark missing information as a clarification question. Identify possible duplicates.

## Prompt 2 - Defect report improvement
Improve the grammar and structure of the defect report in defect-reports/defect-report.md. Preserve all observed facts. Do not invent browser details, logs, severity, root cause, or reproduction steps. Mark unknown fields as "Not provided".

## Prompt 3 - Automation review
Review the Postman test scripts in collection.json. Check whether each assertion matches the request and response, whether assertions are meaningful, whether data or secrets are exposed, and whether the scripts are maintainable. Do not invent API behavior. Explain each proposed change and provide corrected Postman test scripts.

## Prompt 4 - Failure debugging
I ran `npm test` and received this exact output:
[PASTE YOUR REAL TERMINAL ERROR HERE]

The requirement/contract is:
[PASTE THE RELEVANT DOCUMENTED API BEHAVIOR HERE]

Identify whether the failure is likely caused by the product/API, test assertion, configuration, or environment. Propose the smallest justified fix. Do not remove or weaken an assertion merely to make the test pass.
