# Human-reviewed test case draft

## Source used
Demo API behavior for Postman Echo:
- GET `/get` echoes query parameters.
- POST `/post` echoes a submitted JSON body.

These are demo-service checks, not requirements for a student registration or login application.

| ID | Scenario | Steps / Data | Expected result | Type |
|---|---|---|---|---|
| TC-01 | GET query parameters | Send GET with `foo1=bar1` and `foo2=bar2` | Successful response; JSON contains both submitted values | Positive |
| TC-02 | POST JSON body | Send POST with student, course and lab fields | Successful response; JSON echoes the submitted values | Positive |
| TC-03 | GET without optional query values | Remove query parameters and send GET | Confirm service response; do not assume a specific error because no such rule is specified | Exploratory / clarification |
| TC-04 | POST with malformed JSON | Send invalid JSON | Observe and document actual service behavior; expected behavior must be confirmed against the service contract | Negative / clarification |

## Human review notes
- The collection currently automates TC-01 and TC-02.
- TC-03 and TC-04 are candidate exploratory tests, not asserted as fixed business rules.
- No authentication, rate limit, exact error message, or HTTP status for malformed input is assumed.
- Repeated assertions were avoided by checking distinct response properties.
