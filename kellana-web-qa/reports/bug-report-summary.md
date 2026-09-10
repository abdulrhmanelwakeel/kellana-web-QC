# Kellana Web — Bug Report Summary

> **28 defects** logged during test execution. Full detail — reproduction steps, environment, and evidence — is in the source spreadsheet under `bug-reports/`.

| # | Title | Priority | Severity | Source | Category |
|---|---|---|---|---|---|
| 1 | Bug-001 Existing user password is exposed on the Edit User page | High | High | Functional Testing | Code Error |
| 2 | Bug-002  Password reset email is not sent to registered users | Critical | Critical | Functional Testing | Code Error |
| 3 | Bug-003 Users list pagination is missing on the Admin Users page | Medium | Medium | Functional Testing | Code Error |
| 4 | Bug-004 Admin cannot create a new Client user from the Admin Dashboard | High | High | Functional Testing | Code Error |
| 5 | Bug-005 Admin cannot create a new Admin user from the Admin Dashboard | Medium | High | Functional Testing | Code Error |
| 6 | Bug-006 Admin does not receive a notification when a client updates a program application | High | Medium | Functional Testing | Functional |
| 7 | Bug-007 Admin cannot update program application status from the Admin Dashboard | High | High | Functional Testing | Code Error |
| 8 | Bug-008 Add automatic transition between Waqf slides | Medium | Low | Functional Testing | Enhancement |
| 9 | Bug-009 Admin does not receive notifications for Contact Us and Complaint submissions | High | Medium | Functional Testing | Code Error |
| 10 | Bug-010 About Section Filter Displays Irrelevant Section Options | High | Medium | Functional Testing | Code Error |
| 11 | Bug-011 Media Content Cannot Be Filtered by Hijri Date | Medium | Medium | Functional Testing | Code Error |
| 12 | Bug-012 Age Field Accepts Negative Values in Program Application | Low | Medium | Functional Testing | Code Error |
| 13 | Bug-013 Move Program Objectives Management to Program Page Sections | Low | Low | Client Feedback | Enhancement |
| 14 | Bug-014 Program Media Images Cannot Be Previewed or Downloaded | Medium | Low | Client Feedback | Enhancement |
| 15 | Bug-015 Logged-In Client Is Redirected to Login When Applying for a Program | High | Medium | Functional Testing | Code Error |
| 16 | Bug-016 Job application submission does not send notification/email to admin | Critical | Critical | Functional Testing | Code Error |
| 17 | Bug-017 Request chat status cannot be changed to Under Review and close action does not update status | High | High | Functional Testing | Code Error |
| 18 | Bug-018 Deleted user's requests are still visible in request management | High | High | Functional Testing | Code Error |
| 19 | Bug-019 Membership types cannot be managed by admin and are missing from application form | High | High | Functional Testing | Code Error |
| 20 | Bug-020 Notification unread counter is not cleared after opening notification | Medium | Medium | Functional Testing | Enhancement |
| 21 | Bug-021 Health content is placed outside Homepage and managed as separate full static pages | Medium | Medium | Functional Testing | UI/UX |
| 22 | Bug-022 Deleted user's active session remains valid and allows new applications | Critical | Critical | Security Testing | Security |
| 23 | Bug-023 Archived requests of a deleted user do not remain archived after logout and refresh | Medium | Low | Functional Testing | Code Error |
| 24 | Bug-024 Job application CV upload accepts unsupported file types instead of PDF only | Medium | Low | Functional Testing | Validation |
| 25 | Bug-025 Volunteer category does not include a Volunteer Applications submenu | High | High | Functional Testing | Missing Functionality |
| 26 | Bug-026 User does not receive notification or email when admin updates Volunteer or Membership request status | High | High | Functional Testing | Code Error |
| 27 | Bug-027 Newsletter email does not contain unsubscribe option | Medium | Medium | Functional Testing | Code Error |
| 28 | Bug-028 Admin can modify another admin notification read status | High | High | Functional Testing | Code Error |

## Selected defects — detail

### Bug-001 Existing user password is exposed on the Edit User page
**Priority:** High · **Severity:** High · **Source:** Functional Testing  
*Area:* Code Error  

On the Admin Edit User page, the optional New Password field is pre-populated with the user's readable password. Steps: Log in as an Admin; navigate to the Users list; open an existing user for editing; inspect the New Password field. Expected Result: The existing password must never be retrieved or displayed, and the New Password field must remain empty until the Admin enters a replacement password. Actual Result: A readable password is displayed in the New Password field, allowing the Admin or anyone with access to the page to view it.

### Bug-002  Password reset email is not sent to registered users
**Priority:** Critical · **Severity:** Critical · **Source:** Functional Testing  
*Area:* Code Error  

When a registered user submits a password reset request using a valid registered email address, the system fails to send the password reset email and displays an error message. Steps to Reproduce: 1. Open the Login page. 2. Click Forgot Password. 3. Enter a valid registered email address. 4. Click Send Reset Link. 5. Check the displayed message and the registered email inbox. Expected Result: A password reset email containing a valid reset link should be sent successfully to the registered email address, and a success confirmation should be displayed. Actual Result: The password reset email is not sent, and the system displays the message: "فشل إرسال البريد الإلكتروني. يرجى المحاولة لاحقًا".

### Bug-003 Users list pagination is missing on the Admin Users page
**Priority:** Medium · **Severity:** Medium · **Source:** Functional Testing  
*Area:* Code Error  

On the Admin Users page, creating multiple users does not divide the users list into separate pages. The page displays all users in one vertically scrollable list, and no Next or Previous pagination controls are available. Steps to Reproduce: 1. Log in as an Admin. 2. Create enough users to require multiple pages. 3. Navigate to /admin/users. 4. Review the users list and attempt to navigate between pages. Expected Result: The users list should be divided into pages, and the Admin should be able to navigate using Next, Previous, or page-number controls. Actual Result: All users are displayed in one scrollable list, and pagination controls are missing.

### Bug-004 Admin cannot create a new Client user from the Admin Dashboard
**Priority:** High · **Severity:** High · **Source:** Functional Testing  
*Area:* Code Error  

The Admin Dashboard does not provide a functional option to create a new user with the Client role. The Admin can change the role of an existing user, but cannot create a new Client user. Steps to Reproduce: 1. Log in as an Admin. 2. Open the Admin Dashboard. 3. Navigate to the Users page. 4. Attempt to create a new user with the Client role. Expected Result: The Admin should be able to enter valid user information, select the Client role, and create the user successfully. Actual Result: The Admin cannot create a new Client user from the Admin Dashboard.

### Bug-005 Admin cannot create a new Admin user from the Admin Dashboard
**Priority:** Medium · **Severity:** High · **Source:** Functional Testing  
*Area:* Code Error  

The Admin Dashboard does not provide a functional option to create a new user with the Admin role. The Admin can change the role of an existing user, but cannot create a new Admin user. Steps to Reproduce: 1. Log in as an Admin. 2. Open the Admin Dashboard. 3. Navigate to the Users page. 4. Attempt to create a new user with the Admin role. Expected Result: The Admin should be able to enter valid user information, select the Admin role, and create the user successfully. Actual Result: The Admin cannot create a new Admin user from the Admin Dashboard.

### Bug-006 Admin does not receive a notification when a client updates a program application
**Priority:** High · **Severity:** Medium · **Source:** Functional Testing  
*Area:* Functional  

When a Client edits and successfully saves an existing program application, no notification is generated or displayed for the Admin. Steps to Reproduce: 1. Log in as a Client. 2. Open an existing program application. 3. Modify one or more fields. 4. Save the changes successfully. 5. Log in to the Admin Dashboard. 6. Check the Admin notifications. Expected Result: The Admin should receive a notification indicating that the Client updated the program application. Actual Result: The application is updated successfully, but no notification is displayed or received by the Admin.

### Bug-007 Admin cannot update program application status from the Admin Dashboard
**Priority:** High · **Severity:** High · **Source:** Functional Testing  
*Area:* Code Error  

When an Admin attempts to update a submitted program application from Under Review to Accepted, the page refreshes without saving the selected status. No success or error message is displayed. Steps to Reproduce: 1. Submit an application for any program. 2. Verify that the application is submitted successfully and the confirmation notification appears. 3. Log in to the Admin Dashboard. 4. Open the submitted application. 5. Change the status from Under Review to Accepted. 6. Save the change. Expected Result: The application status should be updated to Accepted, the change should be saved successfully, and a confirmation message should be displayed. Actual Result: The page refreshes, the application status remains Under Review, the change is not saved, and no success or error message is displayed.

### Bug-008 Add automatic transition between Waqf slides
**Priority:** Medium · **Severity:** Low · **Source:** Functional Testing  
*Area:* Enhancement  

The Waqf section supports manual navigation between multiple Waqf items using the Previous and Next arrows, but the slides do not transition automatically. Expected Result: The Waqf slider should automatically move to the next item after a defined number of seconds while keeping the manual navigation arrows available. Actual Result: Users must navigate between Waqf items manually because the slider does not transition automatically. Related Test Case References: TC-235, TC-236.

### Bug-009 Admin does not receive notifications for Contact Us and Complaint submissions
**Priority:** High · **Severity:** Medium · **Source:** Functional Testing  
*Area:* Code Error  

When a user successfully submits either the Contact Us form or the Complaints form, the submission is completed and a success message is displayed to the user, but no notification is generated or displayed for the Admin. Steps to Reproduce: 1. Open the Contact Us page. 2. Enter valid information and submit the form. 3. Verify that the success message is displayed. 4. Log in to the Admin Dashboard and check notifications. 5. Repeat the same steps using the Complaints form. Expected Result: The Admin should receive a notification after every successful Contact Us or Complaint submission, including sufficient information to identify and review the submitted request. Actual Result: Both forms are submitted successfully and a success message is displayed to the user, but the Admin does not receive any notification for either submission. Test Case References: TC-315, TC-316.

### Bug-010 About Section Filter Displays Irrelevant Section Options
**Priority:** High · **Severity:** Medium · **Source:** Functional Testing  
*Area:* Code Error  

On the Admin Dashboard About Association management page, the Section filter displays options that are not available or required in this module, including “من نحن”، “الرؤية”، “الرسالة”، and “القيم”. The create form supports only “عن الجمعية” and “إدارة الجمعية”, so the filter should contain the same valid section values. Steps to Reproduce: 1. Log in as Admin. 2. Navigate to the “التعريف بالجمعية” management page. 3. Open the Section filter dropdown. 4. Review the displayed options. 5. Open the create form and compare its Section dropdown options. Expected Result: The Section filter should display only “عن الجمعية” and “إدارة الجمعية”, matching the available sections in the create form. Actual Result: The filter displays additional irrelevant section options such as “من نحن”، “الرؤية”، “الرسالة”، and “القيم”.

### Bug-011 Media Content Cannot Be Filtered by Hijri Date
**Priority:** Medium · **Severity:** Medium · **Source:** Functional Testing  
*Area:* Code Error  

The Media Content page displays records using Hijri dates, but the available date filter supports Gregorian dates only (MM/DD/YYYY). Steps to Reproduce: 1. Log in to the Admin Dashboard. 2. Navigate to Media Content. 3. Open a media category (e.g., Agreements or News). 4. Open the additional filters. 5. Attempt to filter records using the Hijri date displayed in the list. Expected Result: The Admin should be able to filter media content using Hijri dates, matching the dates displayed in the records. Actual Result: The date filter supports Gregorian dates only (MM/DD/YYYY), preventing filtering by the displayed Hijri dates.

### Bug-012 Age Field Accepts Negative Values in Program Application
**Priority:** Low · **Severity:** Medium · **Source:** Functional Testing  
*Area:* Code Error  

The Age field in the program application accepts negative numbers, although age cannot be below zero. Steps to Reproduce: 1. Log in as a client. 2. Open a program containing an Age field. 3. Open the application form. 4. Enter a negative value such as -16. 5. Complete the remaining required fields. 6. Attempt to submit the application. Expected Result: The Age field should reject negative values, display a clear validation message, and prevent submission until a valid age is entered. Actual Result: The Age field accepts negative values without displaying a validation error.

