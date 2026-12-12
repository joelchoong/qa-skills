# QA checklist: what testers usually check

Use this as a **sweep** while writing the plan (step 5 of `nexus-qa-testing`). For each section, decide whether it applies to this feature. Turn the items that apply into tests; list the sections that don't apply in one line at the gate ("Checked, not applicable: …"), so the reviewer sees they were considered. Never paste the whole list in as tests.

Unknown rules and limits stay placeholders (`<MAX_LEN>`, `<MIN_AGE>`) and become open questions. Never guess a limit or a message.

## 1. Test design techniques

Use these to pick a few inputs that find most bugs, instead of trying everything.

| Technique | Use it when | How |
|---|---|---|
| **Equivalence classes** | A field accepts a range or a kind of value | One valid value per class and one invalid value per class (e.g. age: a valid adult, under the minimum, over the maximum, not a number) |
| **Boundary values** | There is a limit (length, amount, count, date, age) | Test at the limit, just below and just above: `<MIN>-1`, `<MIN>`, `<MAX>`, `<MAX>+1` |
| **Decision table** | Two or more rules combine (e.g. discount only if member AND over a minimum) | One row per combination that changes the outcome; one test per row |
| **State transition** | Something moves through states (draft, submitted, paid, cancelled; logged in / out) | Test each allowed move, and at least one move that must not be allowed |
| **Pairwise** | Many options multiply (plan × add-on × payment type) | Cover every pair of options at least once, not every combination |
| **Negative testing** | Every input and action | For each "should work" test, add at least one "should be refused" test |
| **Error guessing** | Always, last | What has broken in similar features before? Add those |

## 2. Input validation, per field

Write **one validation test per field** (or per group of similar fields), as a data-driven card: a small table of inputs and what should happen for each (format in the SKILL.md). Cover what applies:

| Check | Inputs to try |
|---|---|
| Required | Empty; only spaces; cleared after being filled |
| Length | Shortest allowed, `<MIN>-1`, `<MAX>`, `<MAX>+1`; does the field stop typing at the limit or show an error? |
| Type and format | Letters in a number field; number in a name field; wrong pattern (email without @, phone too short, ID or postcode with wrong digit count) |
| Characters | Leading and trailing spaces (trimmed?); emoji; accented and non-Latin letters (names: apostrophe, hyphen, e.g. O'Neil, Siti-Aishah); special characters `< > " ' & ;` |
| Number values | 0; negative; decimals where whole numbers are expected; very large; leading zeros; thousands separators and currency symbols typed in |
| Dates | Today, past, future; 29 Feb; 31st in a 30-day month; minimum and maximum age or date; typed vs picked from a calendar |
| Copy and paste | Pasting a value with spaces, dashes or line breaks; pasting over the max length |
| Dropdowns and choices | Default (is something pre-selected that shouldn't be?); every option shows the right follow-up fields; changing the choice clears or keeps dependent fields correctly |
| Dependent fields | Field B required only when A is set; changing A after B is filled |
| Prefilled values | Correct, editable when they should be, not wrongly flagged as errors |
| Mobile keyboard | Number fields open a number keypad; email opens an email keyboard (note it, can only be checked on a real device) |

## 3. Validation behaviour (how errors show)

| Check | What to look for |
|---|---|
| When errors appear | As you type, when leaving the field, or only on submit; consistent across fields |
| Message | Next to the field, says what is wrong and how to fix it, matches the design and the ticket wording; no technical text ("null", "undefined", error codes) |
| Clearing | The error disappears once the value is fixed, without a page reload |
| Submit blocked | An invalid form can't be submitted; the button is disabled or the submit shows all errors; focus or scroll goes to the first error |
| Nothing lost | Valid values stay filled after an error or a failed submit |
| Server-side check | If the browser lets an invalid value through, the server should still refuse it (only test this on a test environment, with the user's OK) |

## 4. Main flow and business rules

- Each acceptance criterion's happy path, end to end.
- Each business rule as its own test, with the decision table when rules combine.
- Calculations recalculated by hand: totals, discounts, tax, rounding (to 2 decimals? up or down?), currency format.
- Defaults and pre-selected options are the intended ones.

## 5. Navigation, state and session

| Check | What to look for |
|---|---|
| Back and forward | Browser back mid-flow keeps the entered data or warns; no duplicate actions |
| Refresh | Reloading mid-flow keeps or restores the state, or clearly starts over |
| Deep link | Opening a mid-flow URL directly, or a used / expired link |
| Double action | Double-click or double-tap on submit, pay or add: only one action happens |
| Two tabs | The same flow open twice; changing it in one tab |
| Session | Session timeout mid-flow; logged out then back; expired link |
| Leaving | Closing with unsaved changes warns (if designed to) |

## 6. Feedback and screen states

- **Loading:** spinner or skeleton shows; buttons disabled while waiting; no flash of wrong values.
- **Empty:** no items, no results, first-time user.
- **Error:** network or server failure shows a friendly message and a way to retry; nothing half-saved.
- **Success:** confirmation shows the right details; the next step is clear.
- **Disabled and hidden:** things that shouldn't be usable aren't.

## 7. UI and copy

- Copy matches the ticket and the design: spelling, grammar, tone, every language the product supports.
- Numbers, dates, currency and phone formats are the local ones and consistent across screens.
- Long text (long names, long addresses, translated text) wraps without breaking the layout.
- Images and icons load; links and buttons go where they say; no placeholder or test text left in.

## 8. Devices and browsers

- Phone (about 390 px), tablet (about 768 px), desktop (1280 px and wider); portrait and landscape where it matters.
- Nothing cut off, overlapping or needing sideways scrolling; tap targets big enough.
- Browsers the product supports (note which were only emulated; real iPhone Safari and Android Chrome go under Not covered unless tested).

## 9. Accessibility basics

- Every field has a visible label (not only a placeholder).
- Keyboard only: tab order is logical, focus is visible, everything can be reached and used.
- Errors are announced in text, not by colour alone.
- Images and icon buttons have text alternatives.
- Text contrast is readable.

## 10. Security and privacy basics (read-only checks)

- Personal data is masked where it should be (ID numbers, card numbers); not shown in the URL.
- Another person's record can't be opened by changing an ID in the URL (only check with test data and the user's OK).
- Logged-out users can't reach pages that need a login.
- Special characters `< > " '` entered in a field show as plain text, not as formatting or a script.
- No sensitive data or errors in the browser console.

Anything deeper (penetration testing, load testing) is out of scope: put it under Not covered.

## 11. Data and integrations

- What was entered is what gets saved and shown later (summary page, email, PDF, dashboard).
- Third-party parts (payment page, maps, address lookup, OTP) load and fail gracefully.
- Tracking and analytics events: list under Not covered unless the user asks to check them.

## 12. Regression

- Screens and features next to the change that share its code, data or components.
- Anything the ticket's comments say was broken before.
