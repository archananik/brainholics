 Bug ID: B-01
**Title:** Unable to register new user – “Email rate limit exceeded”  
**Severity:** High  
**Module:** Signup  
**Steps:**  
1. Go to Signup page->click on Register
2. Enter new email and password  
3. Click Register Button 
**Expected:** User should register successfully  
**Actual:** Displays “Email rate limit exceeded” for all emails  
**Root Cause:** Backend – Improper rate limiter configuration on signup endpoint  


---

 Bug ID: B-02
**Title:** Google Sign-in not working (unsupported provider error)  
**Severity:** Major  
**Module:** Login & Signup  
**Steps:**  
1. Click “Sign in with Google”  
2. Observe JSON error  
**Expected:** OAuth popup should open for Google login  
**Actual:** API returns 400 error: “Unsupported provider: provider is not enabled”  
**Root Cause:** Backend – Google OAuth provider not configured in auth service  

--------
 Bug ID: B-03
**Title:** Forgot Password always shows success message for all emails  
**Severity:** Medium  
**Module:** Forgot Password  
**Steps:**
1. Click “Forgot Password” on Login page  
2. Enter any email (registered or not)  
3. Click “Submit”  
**Expected:** Should show error for unregistered emails, or generic security-safe message  
**Actual:** Always shows “Password reset link sent to your email”  
**Root Cause:** Backend / Design decision – endpoint likely suppresses invalid email feedback for security reasons  

--------------------
Bug ID: B-04

Title: Console error_Uncaught TypeError: Cannot read properties of null (reading 'contentWindow')
Severity:Low
Module: Login/Logout
Steps:

1. Launch Enrich Minion 
2. Go to URL https://enrichminion.vercel.app/enrichment/phone-finder
3. Observe Console Error

Expected: There should not be any console error
Actual: Console throwsCannot read properties of null

Bug ID: B-05

Title: Missing client-side email validation and unnecessary API call on Forgot Password
Severity: Medium
Module: Forgot Password
Steps:

1. Go to Forgot Password page
2. Enter an invalid email format (e.g., abc@)
3. click “Submit”

Expected: Client-side validation should prevent submission and show an error message for invalid email. No API call should be made.
Actual: No validation occurs, the API is called unnecessarily, and backend may return an error.
Root Cause: Frontend – Missing email format validation before sending request to backend
