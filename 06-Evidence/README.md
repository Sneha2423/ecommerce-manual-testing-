# Test Evidence & Screenshots

Store screenshots, screen recordings, and downloaded test artifacts (such as `invoice.txt`) in this folder.

## Recommended Naming Convention
- **Passed / Verification Proof:** `<TestCaseID>_<short_description>.png`  
  Example: `TC-CHK-06_order_confirmation.png`
- **Bug Evidence:** `<BugID>_<short_description>.png` (or `.mp4` / `.gif`)  
  Example: `BUG-01_cart_negative_quantity.png`

## Linking Evidence in Markdown
Reference screenshots inside `04-Bug-Reports/Bug_Report_Log.md` using relative paths:
```markdown
![BUG-01 Screenshot](../06-Evidence/BUG-01_cart_negative_quantity.png)
```
