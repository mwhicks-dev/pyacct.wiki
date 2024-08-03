Welcome to the pyacct wiki! Pyacct is a compact software that manages integered-keyed accounts and UUID-keyed sessions. 

The sign-up and log-in API routes do not require authentication, but everything else will require the session UUID passed through the header as authorization (with no indication of the user's serial in the URI).

Accounts are separated into two tables, one with the ID and username and one with the ID and password. This is for data safety (the password should never be sent back to the user). Passwords are hashed with a salt, which is generated pseudo-randomly on the submission of the password and stored with the hashed password.

The session table contains its UUID, the time it was created, and the last time it was used. A separate join table associates session ID and user ID, the latter of which can be queried by way of the former so that other services can be added on top of this one. Sessions expire after 24 hours, or after they have been unused for an hour.

This service is not natively end-to-end encrypted. Use HTTPS or some other overlying encryption detail.