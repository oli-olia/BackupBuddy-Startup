# QA Testing & Peer Review Documentation

## Test Cases

| Test ID | Objective | Preconditions | Steps | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-1** | Normal backup | User is logged in | Select a PDF file and click "Back up now" | File is saved to cloud; success message appears | — | Not Run |
| **TC-2** | Invalid input | User is logged in | Attempt to upload a file larger than 50 MB | Clear error message is shown; upload is blocked | — | Not Run |
| **TC-3** | Access control | User B is logged in | Open User A's private backup link | Access is denied (403 Forbidden) | — | Not Run |

## Peer Review Finding
* **Title:** The "Restore" button is too small.
* **Steps to reproduce:** Open the main dashboard and look for the file recovery option.
* **Expected result:** The "Restore" button should be immediately visible and easy to find.
* **Actual result:** Reviewers took extra time to locate the button on the screen.
* **Suggested improvement:** Increase the size of the "Restore" button and use a high-contrast colour.
