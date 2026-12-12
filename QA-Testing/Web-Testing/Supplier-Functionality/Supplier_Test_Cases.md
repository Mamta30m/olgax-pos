**Application:** Olgax POS  
**Module:** Supplier Management  
**Feature:** Create and Edit Supplier  
**Testing Type:** Manual Functional Testing  
**Verification Tool:** Chrome Developer Tools (Inspect → Network)  
**Total Test Cases:** 12

**Testing Note:** Network requests and responses were inspected using Chrome Developer Tools while performing supplier creation and editing operations through the application. No separate API requests were executed using Postman.
# Supplier Functionality – Test Cases & Execution Results


## 2. Test Execution Summary

| Status | Count |
|---|---:|
| PASS | 2 |
| FAIL | 10 |
| NOT EXECUTED | 0 |
| **Total Executed** | **12** |

---

# 3. Supplier Creation Test Cases

### TC01 – Create Supplier with Only Required Name

**Objective:** Verify that a supplier can be created by entering only the mandatory Name field.

**Test Steps:**
1. Navigate to the Supplier section.
2. Click Add Supplier.
3. Enter supplier name.
4. Leave Contact, Email, Phone and Note fields empty.
5. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Blank
- Email: Blank
- Phone: Blank
- Note: Blank

**Expected Result:** Supplier should be created successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC02 – Create Supplier with Name and Contact Only

**Objective:** Verify supplier creation with Name and Contact fields.

**Test Steps:**
1. Navigate to Add Supplier.
2. Enter supplier name.
3. Enter contact person name.
4. Leave Email, Phone and Note fields empty.
5. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Sample Contact
- Email: Blank
- Phone: Blank
- Note: Blank

**Expected Result:** Supplier should be created successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC03 – Create Supplier with Contact and Email

**Objective:** Verify supplier creation with Name, Contact and Email.

**Test Steps:**
1. Navigate to Add Supplier.
2. Enter supplier name.
3. Enter contact person name.
4. Enter a valid email address.
5. Leave Phone and Note fields empty.
6. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Sample Contact
- Email: Valid email address
- Phone: Blank
- Note: Blank

**Expected Result:** Supplier should be created successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC04 – Create Supplier with Contact, Email and Phone

**Objective:** Verify supplier creation with Name, Contact, Email and Phone.

**Test Steps:**
1. Navigate to Add Supplier.
2. Enter supplier name.
3. Enter contact person name.
4. Enter a valid email address.
5. Enter a valid phone number.
6. Leave Note empty.
7. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Sample Contact
- Email: Valid email address
- Phone: Valid phone number
- Note: Blank

**Expected Result:** Supplier should be created successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC05 – Create Supplier with All Fields

**Objective:** Verify supplier creation when all available fields are completed.

**Test Steps:**
1. Navigate to Add Supplier.
2. Enter supplier name.
3. Enter contact person name.
4. Enter a valid email address.
5. Enter a valid phone number.
6. Enter a note.
7. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Sample Contact
- Email: Valid email address
- Phone: Valid phone number
- Note: Creating new account for supplier.

**Expected Result:** Supplier should be created successfully.

**Actual Result:** Account created successfully.

**Status:** PASS

---

### TC06 – Create Supplier Without Name

**Objective:** Verify validation when the mandatory Name field is empty.

**Test Steps:**
1. Navigate to Add Supplier.
2. Leave Name empty.
3. Enter the other supplier details.
4. Click Save.

**Test Data:**
- Name: Blank
- Contact: Sample Contact
- Email: Valid email address
- Phone: Valid phone number
- Note: Creating new account for supplier.

**Expected Result:** Supplier should not be created and a validation message should appear.

**Actual Result:** Validation message displayed: "Please fill out this field."

**Status:** PASS

---

# 4. Supplier Editing Test Cases

### TC07 – Edit Supplier Without Contact

**Objective:** Verify supplier editing when the Contact field is empty.

**Test Steps:**
1. Navigate to the Supplier section.
2. Select an existing supplier.
3. Click Edit.
4. Clear the Contact field.
5. Keep the other fields populated.
6. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Blank
- Email: Valid email address
- Phone: Valid phone number
- Note: Creating new account for supplier.

**Expected Result:** Supplier details should be updated successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC08 – Edit Supplier Without Email

**Objective:** Verify supplier editing when the Email field is empty.

**Test Steps:**
1. Navigate to the Supplier section.
2. Select an existing supplier.
3. Click Edit.
4. Clear the Email field.
5. Keep the other fields populated.
6. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Sample Contact
- Email: Blank
- Phone: Valid phone number
- Note: Creating new account for supplier.

**Expected Result:** Supplier details should be updated successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC09 – Edit Supplier Without Phone

**Objective:** Verify supplier editing when the Phone field is empty.

**Test Steps:**
1. Navigate to the Supplier section.
2. Select an existing supplier.
3. Click Edit.
4. Clear the Phone field.
5. Keep the other fields populated.
6. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Sample Contact
- Email: Valid email address
- Phone: Blank
- Note: Creating new account for supplier.

**Expected Result:** Supplier details should be updated successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC10 – Edit Supplier Without Note

**Objective:** Verify supplier editing when the Note field is empty.

**Test Steps:**
1. Navigate to the Supplier section.
2. Select an existing supplier.
3. Click Edit.
4. Clear the Note field.
5. Keep the other fields populated.
6. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Sample Contact
- Email: Valid email address
- Phone: Valid phone number
- Note: Blank

**Expected Result:** Supplier details should be updated successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC11 – Edit Supplier with Only Name

**Objective:** Verify supplier editing when only the Name field is populated and all optional fields are empty.

**Test Steps:**
1. Navigate to the Supplier section.
2. Select an existing supplier.
3. Click Edit.
4. Keep the Name field populated.
5. Clear Contact, Email, Phone and Note fields.
6. Click Save.

**Test Data:**
- Name: ABC Store
- Contact: Blank
- Email: Blank
- Phone: Blank
- Note: Blank

**Expected Result:** Supplier details should be updated successfully.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL

---

### TC12 – Edit Supplier Without Name

**Objective:** Verify validation when the mandatory Name field is empty during supplier editing.

**Test Steps:**
1. Navigate to the Supplier section.
2. Select an existing supplier.
3. Click Edit.
4. Clear the Name field.
5. Keep the other fields populated.
6. Click Save.

**Test Data:**
- Name: Blank
- Contact: Sample Contact
- Email: Valid email address
- Phone: Valid phone number
- Note: Creating new account for supplier.

**Expected Result:** Supplier should not be updated and a validation message should appear.

**Actual Result:** Validation message displayed: "Please fill out this field."

**Status:** PASS

---

# 5. Issues Identified

## Issue 001 – Supplier Creation Returns HTTP 400 Error

**Related Test Cases:** TC01, TC02, TC03, TC04

**Description:** Supplier creation returned an HTTP 400 Bad Request response when some optional fields were left empty.

**Expected Result:** Supplier should be created successfully when the required Name field is provided and optional fields are left empty.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL – Requires investigation.

## Issue 002 – Supplier Editing Returns HTTP 400 Error

**Related Test Cases:** TC07, TC08, TC09, TC10, TC11

**Description:** Supplier editing returned an HTTP 400 Bad Request response when individual optional fields or all optional fields were left empty.

**Expected Result:** Supplier details should be updated successfully when optional fields are empty.

**Actual Result:** HTTP 400 Bad Request – `[object Object]`

**Status:** FAIL – Requires investigation.

---

# 6. Final Test Execution Summary

| Test Case ID | Scenario | Status |
|---|---|---|
| TC01 | Create supplier with only Name | FAIL |
| TC02 | Create supplier with Name and Contact | FAIL |
| TC03 | Create supplier with Contact and Email | FAIL |
| TC04 | Create supplier with Contact, Email and Phone | FAIL |
| TC05 | Create supplier with all fields | PASS |
| TC06 | Create supplier without Name | PASS |
| TC07 | Edit supplier without Contact | FAIL |
| TC08 | Edit supplier without Email | FAIL |
| TC09 | Edit supplier without Phone | FAIL |
| TC10 | Edit supplier without Note | FAIL |
| TC11 | Edit supplier with only Name | FAIL |
| TC12 | Edit supplier without Name | PASS |

**Total Test Cases:** 12  
**Passed:** 2  
**Failed:** 10  
**Not Executed:** 0

## 7. Conclusion

Supplier functionality was tested for both creation and editing scenarios.

The following observations were recorded:

1. Supplier creation with all fields populated worked successfully.
2. Supplier creation without the mandatory Name field correctly displayed a validation message.
3. Supplier creation with some optional fields left empty returned HTTP 400 errors.
4. Supplier editing with optional fields left empty returned HTTP 400 errors.
5. Supplier editing without the mandatory Name field correctly displayed a validation message.

Further investigation is required to identify why supplier creation and editing return HTTP 400 errors when optional fields are empty.

**Overall Testing Status:** Execution completed. Two test cases passed and ten test cases failed.
