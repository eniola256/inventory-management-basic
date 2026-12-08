# Login page - Member 13
Alimi Inioluwa Roqeeb, F/ND/25/3210313

![Login page](login-page.png)

| No. | Element | What it shows or does | Code behind it |
|-----|---------|-----------------------|----------------|
| 1 | Title | "Log in" heading | LoginView constructor, `new LoginForm()` (Vaadin default text) |
| 2 | Username field | Required field marked with * | LoginForm default |
| 3 | Password field | Required field with show/hide eye icon | LoginForm default |
| 4 | Log in button | Sends the username and password to /login | `loginForm.setAction("login")` in LoginView; checked by Spring Security set up in `SecurityConfig.securityFilterChain()` |
| 5 | Forgot password link | Link below the button | LoginForm default; no forgot-password listener is added in the code |
| 6 | Invalid-login message | None visible; the address changes to /login?error | LoginView never calls `loginForm.setError(true)` |

![Invalid login](login-error.png)

Route: `@Route("login")` with `@AnonymousAllowed` in LoginView.
SecurityConfig uses `VaadinSecurityConfigurer` with `loginView(LoginView.class)`, so users who are not logged in are sent to this page.
