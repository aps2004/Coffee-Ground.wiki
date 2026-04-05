Welcome to the Coffee-Ground wiki!
Safety DDOS attack feature

* Rate limiting (slowapi): Login & admin login: 5 req/min, Registration: 3 req/min, Contact form: 5 req/min, Password change: 3 req/min, Global default: 120 req/min per IP
* Brute-force protection: Account locks for 15 minutes after 5 failed login attempts, with clear error message showing remaining lockout time. Auto-clears on successful login.
* TTL auto-cleanup: Failed login attempt records expire after 1 hour via MongoDB TTL index
* All protections tested and verified — brute force lockout triggers correctly, valid logins remain unaffected