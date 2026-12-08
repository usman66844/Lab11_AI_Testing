# Lab 11 -- AI-Generated API Test Cases

**Project:** AI-Assisted API Testing with Postman Echo and Newman\
**Purpose:** Additional test scenarios generated with AI and reviewed
for suitability.

## Important testing note

Postman Echo is a request-inspection service. It returns information
about the HTTP request sent to it; it is not a business application that
validates usernames, passwords, or other business rules. For negative
and boundary scenarios, record the actual response before adding strict
assertions. Do not assume that every invalid input must return HTTP 400.

------------------------------------------------------------------------

## TC-03: GET request without query parameters

-   **Test Scenario:** Send a GET request without query parameters.
-   **Test Steps:**
    1.  Send `GET https://postman-echo.com/get`.
    2.  Check the response status.
    3.  Inspect the `args` object in the response.
-   **Expected Result:** The service returns a JSON response with no
    query parameters in the `args` object.
-   **Priority:** Medium
-   **Suitability:** Suitable for Postman Echo.

## TC-04: GET request with an empty parameter value

-   **Test Scenario:** Send a query parameter with an empty value.
-   **Test Steps:**
    1.  Send `GET https://postman-echo.com/get?name=`.
    2.  Inspect the response JSON.
    3.  Check the returned `args.name` value.
-   **Expected Result:** The response reflects the `name` parameter with
    an empty value.
-   **Priority:** Medium
-   **Suitability:** Suitable for Postman Echo.

## TC-05: GET request with special characters

-   **Test Scenario:** Test URL encoding with special characters.
-   **Test Steps:**
    1.  Send `GET https://postman-echo.com/get?message=hello%20world`.
    2.  Inspect the returned `args` object.
-   **Expected Result:** The returned parameter represents
    `hello world`.
-   **Priority:** Medium
-   **Suitability:** Suitable for Postman Echo.

## TC-06: GET request with repeated query parameters

-   **Test Scenario:** Send the same query parameter more than once.
-   **Test Steps:**
    1.  Send `GET https://postman-echo.com/get?tag=one&tag=two`.
    2.  Inspect the returned `args` object.
-   **Expected Result:** The response represents the repeated parameter
    values. Record the actual response structure; do not assume whether
    the values are returned as an array or another format.
-   **Priority:** Low
-   **Suitability:** Suitable for Postman Echo; verify the actual
    response structure.

## TC-07: POST request with an empty JSON object

-   **Test Scenario:** Send an empty JSON body.
-   **Test Steps:**
    1.  Select POST.
    2.  Set the request body to raw JSON.
    3.  Enter `{}`.
    4.  Send the request.
-   **Expected Result:** Inspect the JSON response and verify whether
    the submitted empty object is echoed in the response data.
-   **Priority:** Medium
-   **Suitability:** Suitable for Postman Echo.

## TC-08: POST request with invalid JSON

-   **Test Scenario:** Send malformed JSON.
-   **Test Steps:**
    1.  Select POST.
    2.  Set the header `Content-Type: application/json`.
    3.  Enter malformed JSON, for example `{"name":`.
    4.  Send the request.
    5.  Record the actual HTTP status and response body.
-   **Expected Result:** The response is recorded and reviewed. Do not
    assume the service must return HTTP 400; confirm its actual behavior
    first.
-   **Priority:** High
-   **Suitability:** Suitable as a negative request-handling experiment,
    but the expected result must be confirmed by execution.

## TC-09: POST request with incorrect content type

-   **Test Scenario:** Send JSON-looking content with a text content
    type.
-   **Test Steps:**
    1.  Select POST.
    2.  Set `Content-Type: text/plain`.
    3.  Enter the body `{"name":"Ali"}`.
    4.  Send the request.
    5.  Inspect the response body and headers.
-   **Expected Result:** Record how the service identifies and returns
    the submitted content. Verify whether it is treated as text or
    parsed JSON; do not assume either behavior.
-   **Priority:** High
-   **Suitability:** Suitable for testing request content-type handling;
    confirm actual behavior.

## TC-10: POST request with boundary-sized input

-   **Test Scenario:** Send a JSON body containing a string of 1,000
    characters.
-   **Test Steps:**
    1.  Select POST.
    2.  Set the body to raw JSON.
    3.  Add a property whose value contains exactly 1,000 characters.
    4.  Send the request.
    5.  Inspect the returned data and verify the string length.
-   **Expected Result:** Verify whether the service receives and echoes
    the complete submitted string.
-   **Priority:** Medium
-   **Suitability:** Suitable as a basic payload-size boundary
    experiment. It does not establish the service's maximum supported
    payload size.

------------------------------------------------------------------------

## Summary

  Test Case ID   Test Type                           Priority
  -------------- ----------------------------------- ----------
  TC-03          Missing query parameters            Medium
  TC-04          Empty query parameter value         Medium
  TC-05          Special characters / URL encoding   Medium
  TC-06          Repeated query parameters           Low
  TC-07          Empty JSON object                   Medium
  TC-08          Invalid JSON                        High
  TC-09          Incorrect content type              High
  TC-10          Large input boundary                Medium

## AI Review Record

These are AI-generated proposed test cases. They have not all been
executed yet. Before adding automated assertions:

1.  Execute each scenario in Postman or Newman.
2.  Record the actual HTTP status and response.
3.  Compare the observed response with the expected result.
4.  Correct any expectation that does not match observed behavior.
5.  Mark each case as **Accepted**, **Modified**, or **Rejected** based
    on the review.

**Review status:** Pending execution and human verification.
