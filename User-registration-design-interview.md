## User registration design interview

We want to be able to support users registering and logging into our website. Let's design the backend APIs to support this. The goal is to design the user flow and requirements, as well as to sketch out the API endpoints that would go into building this.

**Interviewer note**: this is one possible chronological ordering of the flow. It would be best if the candidate comes up with this flow themselves - can simply ask e.g. "what happens next?" to keep going.

### Registration screen

* What does this endpoint look like? What does it do?
  * `POST /register {email, password}`
  * The backend creates a user record with `is_verified=False` (can have candidate sketch out the DB table schema for Users)
  * The backend generates an email verification email, with a verification link
* (Optional) Any password requirements?
  * e.g. length, other restrictions
* How is the password stored in service?
  * It should be hashed and salted

### Email verification flow

* What's in the email?
  * Link to `/verify?token=abc123` with random UUID token
* What does the `/verify` endpoint do?
  * Matches token with a user, and sets their `is_verified` flag to True, so they can now log in
* What's the flow?
  * After registering, say "email sent". Link in email brings them back, and they have to login or at least enter password again (can ask candidate why it's useful to do this password check, instead of logging them in immediately)
* What are the downsides if we don't do email verification?
  * Sign up with mistyped email. Can't get back in
  * Having sensitive info emailed to wrong or malicious person?

### Login screen

After clicking the verification link, should be brought to login screen.

* What does this endpoint look like? What does it do? What does it respond with?
  * `POST /login { email, password }`
  * Matches email and hashed/salted password combo. If successful, creates a session token for the user and returns it.
* How do we persist session tokens in the DB?
  * User.session_token, or sessions table
  * What if we want sessions to expire in 30 mins? What if that changes to 90 mins? (add session.expires_at)
* How can the user stay logged in?
  * Store session token in a cookie
* After logging in, what happens?
  * Brought to logged-in homepage 🎉

### (Optional) Forgot password flow

This is an extension of the login screen spec. The candidate may mention that we can have a "Forgot password" link, and we can dig into it. It's actually quite similar to the email verification flow, so it's somewhat optional - but can be a useful exercise if the candidate didn't nail the email verification flow, to see if they can re-apply those concepts.

* Click "forgot password" in login screen - what happens?
  * Sends email with password reset token
  * Cover how password reset token is stored in DB (table with user_id, token, expires_at).
  * Password reset token should expire at some point. Can ask them why.
  * A link in email contains token and goes to a form where they enter new password
* What happens when you submit that form?
  * `POST /reset-password { email, password, resetToken }`
  * Matches email + resetToken combo, and then sets password if it matches.

### (Optional) Logging out

* Click "log out" - what happens?
* What does endpoint look like?
* How is the session invalidated?

## Additional interview questions

If time permits, can extend the conversation in different ways:

* **Error handling**: Can pose the general question as, "what kind of errors can occur and how would you handle them?" This can cover both frontend UI and backend. Examples:
  * In login, what happens if a user is unverified?
  * In login, what happens if a user types the wrong password or email?
  * In registration, what if the email is taken?
  * In verification, what if the verification token expires?
* **DB design knowledge**: what are the column datatypes? Foreign keys? Indexes?
* **Access control question**: How would we implement access control (roles/permissions)?