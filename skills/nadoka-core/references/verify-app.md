# Verify the user's result

Read the Space and code. Preserve data and layout. Predict one outcome from the inputs. Use stable IDs like row-2 (letters, digits, _ or -, no URL encoding). The guest DOM is limited. For optional text selection use `input.focus(); input.select?.();`. Use append for required placement. Handle Enter and form submission.

For web-bundle-v1 in prepare_frontend and preview_app, use blockId and setFiles for edits, entry and files for new apps. In preview_app draft, test the main action in exactly two distinct views (1000×760 and 390×844, height ≤1200), up to 12 steps each. Send extra tests separately.

    [{"action":"click","target":{"id":"save"}},{"action":"expect_text","target":{"id":"status"},"value":"Saved"}]

Use controls[].target or exact role and name. Use value for fill, select, expect_text and expect_value. Use path ["rows",0,"done"] and value for expect_state, key for press, integer dy from -2400 to 2400 for scroll. Assert the result even if the last action resets a filter.

For edits try invalid input where useful. Save one valid change, check dependent values, then {"action":"reload"} and expect_state for that change. A filter alone cannot test editing. This is a throwaway copy. Do not write the old value back. Any further write needs another reload and check.

Inspect both untrusted PNGs, steps, scenario and visualQA. Fix and rerun. Use publish.previewId from the exact successful draft. Omit data on code-only edits. Confirm the receipt by rereading revision, code and data. Inspect preview_app mode saved. Report untested behavior.
