# Access security check - Member 13
Alimi Inioluwa Roqeeb, F/ND/25/3210313

1. Logged out, opened localhost:8080: redirected to /login (inventory page not shown)
2. Wrong password: stayed on the login page at /login?error; no error message was visible
3. Valid login: In stock page loaded
4. New private window: login page shown again

I verified the existing login protection (SecurityConfig with VaadinSecurityConfigurer
and LoginView). I did not add new security code.
