# Login integration test - Member 13
Alimi Inioluwa Roqeeb, F/ND/25/3210313

| No. | Test | Expected | Actual | Result |
|-----|------|----------|--------|--------|
| 1 | Open localhost:8080 while logged out | Redirect to /login | Redirected to /login | Pass |
| 2 | Correct username, wrong password | Stay on login page with an error | /login?error, no error message shown | Fail |
| 3 | Wrong username | Stay on login page with an error | /login?error, no error message shown | Fail |
| 4 | Both fields empty | Login not accepted | "Username is required" and "Password is required" shown | Pass |
| 5 | Valid username and password | Open the In stock page | In stock page loaded 4 records from MySQL, ORD-313 shows 9 items | Pass |

Note: wrong credentials are rejected, but no message is shown because LoginView does not call loginForm.setError(true).
