# AI Review Record — Lab 11

## 1. Project Information

- **Project:** Lab 11 — AI-Assisted API Testing
- **API Under Test:** Postman Echo API
- **Automation Tool:** Newman
- **AI Assistant Used:** ChatGPT
- **Test Collection:** collection.json

## 2. Purpose of AI Assistance

AI assistance was used to review the existing API tests and suggest additional test scenarios. The objective was to improve test coverage by including positive, negative, boundary, and exploratory test cases.

## 3. AI-Generated Test Cases

The AI assistant suggested the following eight additional test cases:

| Test ID | Test Scenario |
|---|---|
| TC-03 | GET without query parameters |
| TC-04 | GET with an empty query parameter |
| TC-05 | GET with special characters |
| TC-06 | GET with repeated query parameters |
| TC-07 | POST with an empty JSON object |
| TC-08 | POST with malformed JSON |
| TC-09 | POST with incorrect content type |
| TC-10 | POST with a 1000-character payload |

## 4. Human Review and Modifications

The generated test cases were reviewed and added to the Postman collection.

During execution, TC-07 initially failed because the assertion did not match the actual response structure. The assertion was corrected after examining the response returned by Postman Echo.

TC-08 was treated as an exploratory test because the expected behavior for malformed JSON was not assumed in advance.

TC-09 was used to observe how the API handles a JSON-looking request body sent with the `text/plain` content type.

## 5. Automation Results

The updated collection was executed using Newman.

- Total requests: 10
- Total test scripts: 10
- Pre-request scripts: 1
- Total assertions: 25
- Passed assertions: 25
- Failed assertions: 0

**Final Result: All 10 requests completed successfully, with 25 passing assertions.**

## 6. Conclusion

AI assistance helped generate additional API testing scenarios and improve test coverage. Human review was necessary to verify the generated tests, correct an assertion, and evaluate exploratory test behavior.

The final collection was successfully executed using Newman, and the test results were saved in the JSON report.
