## User registration design interview

We want to be able to support users logging into a website. Let's design the backend APIs to support this.

What user-facing features (or API endpoints) do they think would go into this? What are their requirements?

* Registration
  * What does this endpoint do? (create user record, isVerified=False)
  * Password requirements - length, other restrictions?
  * How is password stored in service? Hashed, salted
  * POST /register {email, password}
* Email verification
  * When is email sent? What's in the email?
     * Link to /verify with random UUID token
  * What's the flow?
    * After registering, say "email sent". Link in email brings them back, and they have to login or at least enter password again (why do this?)
  * What are the risks if we don't do verification?
    * Sign up with mistyped email. Can't get back in
    * Having sensitive info emailed to wrong or malicious person?
* Login / create a session
  * Match email and hashed/salted password combo
  * Returns a session token
  * How to stay logged in? (cookie)
  * How to persist it in DB?
    * User.session_token, or sessions table
* Forgot password flow
  * Click "forgot password" - what happens? (Sends email with reset token)
  * Goes to a form where they enter new password
  * Send request: POST /reset-password { email, password, resetToken }
  * Password reset token should expire at some point (why?)
* What if we want sessions to expire in 30 mins? What if that changes to 90 mins?
  * Add session.expires_at
* (OPTIONAL) How would we implement access control (roles/permissions)?