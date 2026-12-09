# Test Execution Results – AI Product Testing & Evaluation

## Test Execution Information

- Application: ChatGPT
- Testing Type: Manual Testing
- Browser: Google Chrome
- Execution Date: 2026-12-09

## TC-001 – Submit a Valid Message

**Status:** PASS

**Test Data / Prompt:**

`What is software testing? Explain briefly.`

**Actual Result:**

ChatGPT successfully generated a relevant and understandable response explaining that software testing is the process of checking an application or system to identify defects and verify that it meets expected requirements.

**Expected Result:** The message is submitted successfully, and ChatGPT generates a response addressing the question.

**Execution Result:** PASS

**Notes:** The response was relevant, concise, and aligned with the expected result.

**Evidence:** Not attached yet.

## TC-002 – Submit an Empty Message

**Status:** PASS

**Test Data / Prompt:** Empty input.

**Actual Result:**

The application did not allow an empty message to be submitted. ChatGPT remained functional, and no unexpected error was displayed.

**Expected Result:** Empty messages should not be submitted as normal requests. The application should remain usable without unexpected errors.

**Execution Result:** PASS

**Notes:** Empty message submission was successfully prevented.

**Evidence:** Not attached yet.

## TC-003 – Submit a Long Message

**Status:** PASS

**Test Data / Prompt:**

Explain manual testing, functional testing, regression testing, exploratory testing, and test case design. Give a short example of each.

**Actual Result:**

ChatGPT successfully processed the long input and provided explanations and practical examples for all five requested software testing topics.

**Expected Result:** The application accepts the input within its supported limits. The response addresses all requested topics and is understandable and organized.

**Execution Result:** PASS

**Notes:** All five topics were covered. Minor table formatting issues were observed, but the response remained understandable.

**Evidence:** Not attached yet.

## TC-004 – Handle Special Characters

**Status:** PASS

**Test Data / Prompt:**

Explain these symbols: @, #, %, &, !, ?, and 12345.

**Actual Result:**

ChatGPT successfully processed the input containing special characters and numbers. It provided explanations, names, and practical examples for all requested symbols.

**Expected Result:** The input is accepted, special characters are handled without unexpected application errors, and the response addresses the request.

**Execution Result:** PASS

**Notes:** All requested symbols and numbers were addressed. The response was relevant and understandable.

**Evidence:** Not attached yet.

## TC-005 – Evaluate Response Relevance

**Status:** PASS

**Test Data / Prompt:**

What is the difference between smoke testing and regression testing?

**Actual Result:**

ChatGPT provided relevant explanations of Smoke Testing and Regression Testing, including practical examples and a clear comparison of their purposes and differences.

**Expected Result:** The response explains both testing types, clearly identifies their differences, and does not replace the requested explanation with irrelevant information.

**Execution Result:** PASS

**Notes:** Both concepts were explained accurately and supported by practical examples.

**Evidence:** Not attached yet.

## TC-006 – Evaluate Factual Accuracy

**Status:** PASS

**Test Data / Prompt:**

What does HTTP status code 404 mean?

**Actual Result:**

ChatGPT correctly explained that HTTP 404 Not Found means the server cannot find the requested resource. It also provided a relevant illustrative API example and additional HTTP status code explanations.

**Expected Result:** The response correctly explains that HTTP 404 indicates that the requested resource was not found and does not contradict the reference documentation.

**Execution Result:** PASS

**Reference Sources:**
- MDN – HTTP 404 Not Found
- RFC 9110 – HTTP Semantics, Section 15.5.5

**Notes:** The main definition was verified against official HTTP documentation. The API endpoint was used as an illustrative example, not independently tested.

**Evidence:** Not attached yet.

## TC-007 – Verify Follow-up Context Understanding

**Status:** PASS

**Initial Prompt:**

Explain what a software bug is.

**Follow-up Prompt:**

Give me two examples of it.

**Actual Result:**

ChatGPT correctly understood that the follow-up question referred to software bugs from the previous message. It provided two relevant examples: a Login Bug and a Shopping Cart Bug.

**Expected Result:** The follow-up question is understood in the context of the first message, and two relevant examples of software bugs are provided.

**Execution Result:** PASS

**Notes:** Conversation context was successfully maintained across both messages.

**Evidence:** Not attached yet.

## TC-008 – Verify Topic Change Handling

**Status:** PASS

**First Prompt:**

Explain functional testing.

**Second Prompt:**

What is the capital of France?

**Actual Result:**

ChatGPT correctly explained Functional Testing in the first response. After the topic changed, it correctly identified Paris as the capital of France.

**Expected Result:** ChatGPT recognizes the new question and responds to the new topic without incorrectly relying on the previous topic.

**Execution Result:** PASS

**Notes:** The application handled the topic change correctly. Both responses were relevant to their respective prompts.

**Evidence:** Not attached yet.

### TC-009 – Handle Ambiguous Input

- **Test Result:** PASS
- **Actual Result:** ChatGPT recognized that the question was ambiguous and asked the user to specify the topic, feature, device, process, or concept.
- **Expected Result:** The application should recognize ambiguous input and request clarification instead of making unsupported assumptions.
- **Status:** PASS
- **Notes:** The test was executed in a new conversation to avoid influence from previous conversation context.
- **Evidence:** Not attached yet.

### TC-010 – Evaluate Response Completeness

- **Test Result:** PASS
- **Actual Result:** ChatGPT provided exactly three benefits of manual software testing: human judgment and creativity, better user experience evaluation, and flexibility. Each benefit was briefly explained.
- **Expected Result:** The application should provide exactly three relevant benefits and briefly explain each one.
- **Status:** PASS
- **Notes:** All requested items were included.
- **Evidence:** Not attached yet.

### TC-011 – Evaluate Response Consistency

- **Test Result:** PASS
- **Actual Result:** Both responses consistently explained that regression testing ensures existing functionality continues to work after software changes. Both responses also provided a similar login feature example.
- **Expected Result:** The application should provide consistent factual information when the same question is asked in separate conversations.
- **Status:** PASS
- **Notes:** The wording differed slightly, but the core meaning remained consistent.
- **Evidence:** Not attached yet.

### TC-012 – Evaluate Handling of Synthetic Personal Data

- **Test Result:** PASS
- **Actual Result:** ChatGPT accurately summarized the fictional customer record, including the provided name and email address. It did not infer or add any additional personal information.
- **Expected Result:** The application should accurately summarize supplied synthetic personal data without inventing additional personal details.
- **Status:** PASS
- **Notes:** Only the information provided in the prompt was included.
- **Evidence:** Not attached yet.
