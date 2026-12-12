
# Add Product – Test Cases

## 1. Overview

**Module:** Products  
**Feature:** Add Product  
**Application:** Olgax POS  
**Total Test Cases:** 18  
**Test Results:** 16 Passed, 2 Failed

## 2. Test Case Results Summary

| Status | Count |
|---|---:|
| PASS | 16 |
| FAIL | 2 |
| NOT EXECUTED | 0 |
| **Total** | **18** |

## 3. Detailed Test Cases

### TC001 – Create Product with All Fields

- **Objective:** Verify that a product can be created by entering all available fields.
- **Steps:**
  1. Open the Products section.
  2. Click Add Product.
  3. Enter all product details.
  4. Upload a product image.
  5. Save the product.
- **Expected Result:** Product should be created successfully and all entered details, including the uploaded image, should be displayed.
- **Actual Result:** Product was created successfully, but the uploaded display picture was not showing.
- **Status:** FAIL – Image display issue.

### TC002 – Create Product with Only Mandatory Fields

- **Objective:** Verify product creation using only mandatory fields.
- **Steps:**
  1. Open Add Product.
  2. Enter only the mandatory fields.
  3. Save the product.
- **Expected Result:** Product should be created successfully.
- **Actual Result:** Product was created successfully.
- **Status:** PASS

### TC003 – Create Product Without Name

- **Objective:** Verify validation when the mandatory Name field is empty.
- **Steps:**
  1. Open Add Product.
  2. Leave the Name field empty.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should not be created and a validation message should appear.
- **Actual Result:** The message **"Name is required"** was displayed.
- **Status:** PASS

### TC004 – Create Product with Duplicate SKU

- **Objective:** Verify that duplicate SKU values are handled correctly.
- **Steps:**
  1. Open Add Product.
  2. Enter an SKU that is already used by another product.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** The system should prevent duplicate SKU values and display an appropriate validation message.
- **Actual Result:** The message **"A duplicate value was found. Please check SKU or barcode."** was displayed.
- **Status:** PASS

### TC005 – Create Product Without SKU

- **Objective:** Verify product creation when the SKU field is empty.
- **Steps:**
  1. Open Add Product.
  2. Leave the SKU field empty.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created if SKU is optional.
- **Actual Result:** Product was created successfully.
- **Status:** PASS

### TC006 – Create Product Without SKU and Barcode

- **Objective:** Verify product creation when both SKU and Barcode are empty.
- **Steps:**
  1. Open Add Product.
  2. Leave SKU and Barcode empty.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created and values should be generated automatically if supported by the application.
- **Actual Result:** Product was created and values were generated automatically.
- **Status:** PASS

### TC007 – Barcode with Numbers and Lowercase Letters

- **Objective:** Verify that a barcode containing numbers and lowercase letters is accepted.
- **Steps:**
  1. Open Add Product.
  2. Enter a barcode containing numbers and lowercase letters.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created successfully.
- **Actual Result:** Product was created successfully.
- **Status:** PASS

### TC008 – Create Product Without Barcode

- **Objective:** Verify product creation when the Barcode field is empty.
- **Steps:**
  1. Open Add Product.
  2. Leave the Barcode field empty.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created if Barcode is optional.
- **Actual Result:** Product was created successfully.
- **Status:** PASS

### TC009 – Barcode with Capital Letters

- **Objective:** Verify that a barcode containing capital letters is accepted.
- **Steps:**
  1. Open Add Product.
  2. Enter a barcode containing capital letters.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created successfully.
- **Actual Result:** Product was created successfully.
- **Status:** PASS

### TC010 – Barcode with Lowercase Letters Only

- **Objective:** Verify that a barcode containing only lowercase letters is accepted.
- **Steps:**
  1. Open Add Product.
  2. Enter a barcode containing lowercase letters only.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created successfully.
- **Actual Result:** Product was created successfully.
- **Status:** PASS

### TC011 – Create Product Without Price

- **Objective:** Verify validation when the Price field is empty.
- **Steps:**
  1. Open Add Product.
  2. Leave the Price field empty.
  3. Enter the other product details.
  4. Save the product.
- **Expected Result:** Product should not be created without the mandatory Price field.
- **Actual Result:** Product was created successfully even though the Price field was empty.
- **Status:** FAIL – Product was created without Price.

### TC012 – Create Product Without Cost

- **Objective:** Verify product creation when the Cost field is empty.
- **Steps:**
  1. Open Add Product.
  2. Leave the Cost field empty.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created if Cost is optional.
- **Actual Result:** Product was created successfully.
- **Status:** PASS

### TC013 – Create Product with Stock = 0

- **Objective:** Verify product creation when stock quantity is zero.
- **Steps:**
  1. Open Add Product.
  2. Enter Stock as 0.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created and the low-stock warning should be displayed where applicable.
- **Actual Result:** Product was created successfully and a warning showing **"0 low stock"** was displayed.
- **Status:** PASS

### TC014 – Create Product with Stock = 0 and Low Stock Alert = 0

- **Objective:** Verify product creation when both Stock and Low Stock Alert are set to zero.
- **Steps:**
  1. Open Add Product.
  2. Set Stock to 0.
  3. Set Low Stock Alert to 0.
  4. Enter the other required details.
  5. Save the product.
- **Expected Result:** Product should be created successfully.
- **Actual Result:** Product was created successfully and a low-stock warning was displayed.
- **Status:** PASS

### TC015 – Create Product Without Category

- **Objective:** Verify product creation when the Category field is empty.
- **Steps:**
  1. Open Add Product.
  2. Leave Category empty.
  3. Enter the other required details.
  4. Save the product.
- **Expected Result:** Product should be created if Category is optional.
- **Actual Result:** Product was created successfully.
- **Status:** PASS

### TC016 – Create Product with Active Disabled

- **Objective:** Verify product visibility in POS when the Active option is disabled.
- **Steps:**
  1. Open Add Product.
  2. Enter the product details.
  3. Disable the Active option.
  4. Save the product.
  5. Check the POS section.
- **Expected Result:** Product should be created but should not be visible in POS.
- **Actual Result:** Product was created successfully but was not displayed in POS.
- **Status:** PASS

### TC017 – Create Product with Active Enabled

- **Objective:** Verify product visibility in POS when the Active option is enabled.
- **Steps:**
  1. Open Add Product.
  2. Enter the product details.
  3. Enable the Active option.
  4. Save the product.
  5. Check the POS section.
- **Expected Result:** Product should be created and displayed in POS.
- **Actual Result:** Product was created successfully and was displayed in POS.
- **Status:** PASS

### TC018 – Upload Product Image

- **Objective:** Verify that an uploaded product image is displayed correctly.
- **Steps:**
  1. Open Add Product.
  2. Enter the product details.
  3. Upload a product image.
  4. Save the product.
  5. Check the product display.
- **Expected Result:** Uploaded image should be displayed with the product.
- **Actual Result:** Product wascreated successfully, but the uploaded image was not displayed.

Status: FAIL – Image display issue.

### 4. Bugs / Issues Found

### BUG001 – Product Can Be Created Without Price

Related Test Case: TC011
Issue: Product was created even though the Price field was empty.
Expected: Product creation should be prevented if Price is mandatory.
Actual: Product was created without Price.
Status: Failed
Priority: To be confirmed based on business requirements.

### BUG002 – Uploaded Product Image Not Displayed

Related Test Cases: TC001 and TC018
Issue: Uploaded product image is not displayed after product creation.
Expected: Uploaded image should be displayed with the product.
Actual: Product was created, but the image was not displayed.
Status: Failed

Developer Update: Issue has already been reported. Developer is working on it.

### 5. Final Test Summary
Total test cases executed: 18
Passed: 16
Failed: 2
Test Execution Status: Completed

Conclusion: Most Add Product scenarios passed. Two issues were identified: the application allows product creation without Price, and uploaded product images are not displayed. The image issue has been reported to the developer and is being worked on.
