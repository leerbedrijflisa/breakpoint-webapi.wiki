Breakpoint Alpha Authentication uses JWT Bearer Tokens to authenticate users. 

### Obtaining a token
A user token can be requested using `POST /token/`. 
When reaching expiry, it can be refreshed using `GET /token/` when authorized.

### Authenticating using a token
After recieving the token, add it to the Authorization HTTP header as `Bearer {token}`.