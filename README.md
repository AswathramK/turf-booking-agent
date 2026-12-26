# Turf booking agent (personal prototype)

An AI agent built on n8n with Gemini that answers enquiries and takes booking requests for **Kickoff Turf, a fictional football turf**. All data is made up. It is not deployed for a real business.

## What it does
- Answers from a fixed list of facts (hours, prices, cancellation terms, facilities)
- Collects name, phone, date and start time, one missing detail at a time
- Checks the slot before saving a request to Google Sheets
- Records cancellations as "Cancel requested" for a manager to approve
- Passes complaints, refunds and discounts to the manager

## How it works
    Customer <-> AI agent --> date and time tool
                        |--> book slot workflow (double-booking check) --> Google Sheet
                        '--> cancel request workflow ------------------> Google Sheet
    Manager reviews the sheet and confirms or rejects

A second agent plays the customer, then reads the sheet to check each result.

## Test results
23 of 23 scenarios passed (12 core, 11 edge), with no critical failures and 3 minor wording notes. Each was run once. See [tests.md](tests.md).

## Design choices
- The conversation is flexible; saving and checking follow fixed workflow steps
- The agent never confirms a booking; a person does
- No web search, so outside facts cannot enter answers

## Limits
- One run per test, and the tester is also an AI model, so results can vary
- The slot check and save are separate steps: two simultaneous requests could both be saved
- It cannot verify who is typing
- The 12-hour cancellation rule relies on the agent's instructions
- The manager gets no alert

## Files
- `booking-agent-instructions.md`, `tester-agent-instructions.md`
- `book-slot-double-booking-check.json`, `cancel-booking-request.json`, `test-chat-with-agent.json`

To reuse a workflow, import it into n8n, then add your own Google credential, sheet URL and agent ID. The agents and the date and time tool are not part of these exports.
