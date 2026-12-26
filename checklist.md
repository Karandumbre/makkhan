# Production Readiness Checklist

Tick an item only when its "Done when" is true. The numeric targets are starting points; adjust them to your app.

**Priority:** P0 = before launch, P1 = soon after launch, P2 = when traffic needs it.

## 1. Initial setup

- [ ] **S1 (P0) Separate environments**. Done when: local, staging and production each have their own database and secrets.
- [ ] **S2 (P0) Environment variable check**. Done when: the app refuses to start if a required variable is missing, and `.env` is in `.gitignore`.
- [ ] **S3 (P0) Database migrations**. Done when: a new database can be built from the repo with one command.
- [ ] **S4 (P0) Baseline measurements**. Done when: current page load, API p95 and slowest queries are written down, so improvements can be proved.

## 2. Frontend

### Speed
- [ ] **F1 (P0) Debounce search**. Done when: typing a word sends one request about 300 ms after the last key, and older responses never replace newer ones.
- [ ] **F2 (P0) Lazy load images**. Done when: images below the first screen load only on scroll. The main top image must not be lazy loaded.
- [ ] **F3 (P1) Convert photos to WebP**. Done when: photos are served as WebP at the size displayed, with a fallback if you support old browsers.

### Look and feel
- [ ] **F4 (P1) Skeleton loaders**. Done when: no data screen is blank while loading, and each skeleton matches the final layout.
- [ ] **F5 (P1) Optimistic UI for likes**. Done when: a like shows instantly and reverts with a message if the server fails. Never use this for payments.
- [ ] **F6 (P0) Stop layout shift**. Done when: images, ads and embeds have reserved space and CLS is below 0.1.
- [ ] **F7 (P0) Responsive layout**. Done when: every page works at 360, 768, 1024 and 1440 px with no sideways scroll.
- [ ] **F8 (P1) Empty states**. Done when: every list and search explains why it is empty and offers a next step.
- [ ] **F9 (P2) Smooth page transitions**. Done when: transitions take under 300 ms and switch off for users who prefer reduced motion.

## 3. Backend

### Speed
- [ ] **B1 (P0) Remove N+1 queries**. Done when: the query count of a list endpoint stays the same for 10 rows and 100 rows.
- [ ] **B2 (P0) Paginate results**. Done when: every list endpoint has a default and a maximum page size enforced on the server.
- [ ] **B3 (P1) Redis caching**. Done when: hot reads are cached with an expiry, writes clear the cache, private data is keyed per user, and the app still works if Redis is down. Do B1 first, so the cache does not hide slow queries.

### Reliability
- [ ] **B4 (P0) Stateless server**. Done when: sessions and uploads live outside the server, and restarting one server logs nobody out.
- [ ] **B5 (P0) Idempotency keys for payments**. Done when: sending the same payment request twice, even at the same moment, charges once and returns the same result.
- [ ] **B6 (P0) API timeouts**. Done when: every database, Redis and third-party call has a time limit and returns a clear error.
- [ ] **B7 (P1) Queue for heavy work**. Done when: emails, image processing and reports run in a worker, failed jobs retry, and jobs that keep failing go to a dead-letter queue.
- [ ] **B8 (P2) Circuit breaker**. Done when: a failing third-party service is skipped for a short time and the rest of the app keeps working.

## 4. Security

- [ ] **SEC1 (P0) Hash passwords with Argon2id**. Done when: no plain or weakly hashed password remains, and old hashes upgrade at next login. Skip if a login provider stores your passwords.
- [ ] **SEC2 (P0) Keep API keys on the server**. Done when: no secret appears in the browser bundle or git history, and any key that was exposed has been replaced.
- [ ] **SEC3 (P0) Role-based access (RBAC)**. Done when: the server checks the role on every protected endpoint, and users cannot open other users' records by changing an ID.
- [ ] **SEC4 (P0) Prevent SQL injection**. Done when: all queries use parameters or the ORM, and no user input is joined into SQL text.
- [ ] **SEC5 (P0) Rate limiting**. Done when: login, signup, password reset, search and payment have limits shared across all servers and return HTTP 429.
- [ ] **SEC6 (P0) Secure cookies**. Done when: login cookies are `HttpOnly`, `Secure` and `SameSite`, they expire, and forms are protected from CSRF.

## 5. Cloud

AWS names are examples. On another host, use the equivalent.

- [ ] **C1 (P0) Least-privilege access**. Done when: the main admin account has MFA and is not used daily, each service has its own IAM role, and secrets are in Secrets Manager or Parameter Store.
- [ ] **C2 (P0) Private database and Redis**. Done when: the database and Redis cannot be reached from the public internet.
- [ ] **C3 (P0) Budget alert**. Done when: you get an alert before spending passes your limit.
- [ ] **C4 (P0) Automatic backups**. Done when: the database has daily backups with point-in-time recovery, and important file storage (such as S3) has versioning.
- [ ] **C5 (P1) Brotli compression**. Done when: HTML, CSS, JS and JSON return `content-encoding: br` through your CDN (such as CloudFront) or server.
- [ ] **C6 (P1) Load balancer**. Done when: a load balancer (such as AWS ALB) spreads traffic and stops sending it to unhealthy servers. Needs a health check endpoint.
- [ ] **C7 (P2) Horizontal scaling**. Done when: your compute (such as ECS) adds and removes servers by load, and database connections stay under the limit. Needs B4 and C6.

## 6. DevOps and monitoring

- [ ] **D1 (P0) CI pipeline**. Done when: lint, type check, tests and build must pass before a merge.
- [ ] **D2 (P0) Structured logs**. Done when: logs are JSON with a request ID and contain no passwords, tokens or card data.
- [ ] **D3 (P1) Automatic rollback**. Done when: a release that fails health checks returns to the previous version by itself. Migrations must also work with the previous version.
- [ ] **D4 (P1) p95 latency**. Done when: a dashboard shows p95 per endpoint, not only the average.
- [ ] **D5 (P1) Alerts**. Done when: high error rate, high p95 and a growing queue each notify a person.
- [ ] **D6 (P2) OpenTelemetry tracing**. Done when: one request can be followed through API, database, queue and third-party calls.

## 7. Testing

- [ ] **T1 (P0) Integration tests**. Done when: signup, login, search and payment are tested against a real test database in CI.
- [ ] **T2 (P0) Access tests**. Done when: tests prove a normal user is refused admin actions and other users' data.
- [ ] **T3 (P0) Double payment test**. Done when: two simultaneous requests with the same key create one charge.
- [ ] **T4 (P0) Backup restore test**. Done when: a backup has been restored to a new database and the time taken is written down.
- [ ] **T5 (P1) Load test**. Done when: staging handles your expected peak with p95 and error rate inside your targets.
- [ ] **T6 (P1) Failure test**. Done when: with Redis or a third-party service stopped, the app still responds. A deliberately bad release rolls back.

## Suggested order

1. **Foundation:** S1 to S4, D1, T1
2. **Security:** SEC1 to SEC6, C1, C2, T2
3. **Data and payments:** C4, T4, B5, T3, B6
4. **Remaining launch items:** B1, B2, B4, F1, F2, F6, F7, D2, C3
5. **After launch:** all P1 items
6. **When traffic grows:** all P2 items
