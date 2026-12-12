**[BUG]** Unable to Delete Customer Details – Customer Deletion Fails

**Bug Type**: Bug
**Priority**: Medium
**Affected Module**: Customer Management
**Application**: OLGAX POS


**Description**

I am unable to delete customer details from the OLGAX POS system. Whenever I try to delete a customer, the system displays a "Failed to delete the customer" error message, and the customer record remains in the system.

I have tested this issue using multiple browsers, including Google Chrome and Microsoft Edge. I also cleared the browser cache and cookies, but the issue persists.
This suggests that the problem may not be related to browser caching or a browser-specific issue.

**Steps to Reproduce**

1.Log in to the OLGAX POS application.
2.Navigate to the Customer Management section.
3.Select an existing customer.
4.Click the Delete option.
5.Confirm the deletion (if confirmation is requested).
6.Observe the error message.

**Expected Result**
The selected customer should be successfully deleted from the system, and the customer record should no longer appear in the customer list.

**Actual Result**
The system displays the error message:
  "Failed to delete the customer."
The customer record is not deleted and remains in the customer list.

**Browsers Tested**
Google Chrome – Issue persists.
Microsoft Edge – Issue persists.

**Troubleshooting Performed**
1.Tested the deletion process in Google Chrome.
2.Tested the deletion process in Microsoft Edge.
3.Cleared browser cache.
4.Cleared browser cookies.
5.Retested the deletion process.

**Result:** The same error occurs across both browsers.

<img width="947" height="222" alt="customer issue-1" src="https://github.com/user-attachments/assets/729316b4-15c3-4c34-b4f9-a88206498652" />


