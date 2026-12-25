## 0.13.1

Type-check the classes that call Apache HttpClient 5 at compile time, so an upgrade that removes or renames a method there
fails the build instead of failing at runtime. No runtime change.

## 0.13.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

# 0.12.0

Fetch one app token per instance with micronaut-utility-beans 3.0.2 (secure-http-utils 3.4.0): concurrent callers share
it and it is refreshed a minute before it expires, instead of one token per concurrent request.

# 0.11.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1 and micronaut-ui-auth 2.0.1. Upgraded gson 2.15.0. Frontend:
axios 1.23.0, cypress 16.7.0, eslint-plugin-vue 10.14.0 and vite 8.4.5.

# 0.10.0

Trust only auth's published key set for access and session tokens (micronaut-utility-beans 3.0.0 and micronaut-ui-auth
2.0.0): tokens signed with the former shared HS512 key are refused, and the key set loads at startup and refreshes in
the background, so requests never fetch keys themselves.

# 0.9.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0, micronaut-ui-auth 1.3.0):
RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which still need
`signingKey`.

# 0.8.1

Send the internal token when asking auth to reset a password, ahead of auth requiring one.

# 0.8.0

Move the session, refresh and logout onto the shared auth libraries, keeping the
Memowand login page. Nothing reads document.cookie any more and signing in locally
works without forging a token.

# 0.7.0

Update js dependencies.

# 0.6.0

Generate thumbnails and lazy load gallery images.

# 0.5.0

Update dependencies and add unit tests.

# 0.4.0

Fix several infrastructure/deployment issues.

# 0.3.0

Upgrade to Micronaut 5.0.0, Java 25, Gradle 9.5.1, and updated dependencies.

# 0.2.0

Update dependencies and features.
