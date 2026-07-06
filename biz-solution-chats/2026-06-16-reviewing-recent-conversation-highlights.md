# Reviewing recent conversation highlights

- **Created:** 2026-06-16 01:29:31 UTC
- **Updated:** 2026-06-16 01:29:48 UTC
- **Messages:** 2

---

### You

Hi Claude, what were some highlights from our recent conversations?

### Claude

*[Claude used a tool]*

Here are some highlights from our recent conversations:

**Spring Boot & biz-solution-project (most recent, early June)**
We dug into your Bill Service at AMK Cambodia, specifically the batch payment/transaction flow. You correctly identified that the real bottleneck isn't DB inserts — it's the per-row external HTTP calls to payment gateways like Bakong and ABA Pay, each taking 200–500ms. We drew flow diagrams comparing the original one-by-one approach vs. an improved four-phase async flow.

**Local dev environment setup (late May)**
A few sessions focused on getting your macOS dev environment running for `biz-solution-project` — cloning from GitLab, spinning up Docker services (PostgreSQL, Redis, RabbitMQ, Elasticsearch), and resolving Maven 401 errors for private packages (`amk-cryptography`, `amk-common-core`) using a GitLab Personal Access Token in `~/.m2/settings.xml`. Also got a basic Spring Boot app running in IntelliJ with H2 for quick testing.

**ABA Bank PHP report work (April–May)**
Several sessions on `report_a2a.php` — the A2A Merchant Transaction export page. The big challenge was nginx's 2-minute timeout due to slow Bakong API responses. The final solution used `fastcgi_finish_request()` to decouple the browser from the long-running fetch, file-based `.jsonl` caching for large datasets (~900K rows), and `window.location.href` for native browser downloads instead of iframes or fetch+blob.

**Spring Security learning (April)**
Built a Spring Security project with in-memory user registration using a `HashMap` + BCrypt — no database, just `spring-boot-starter-security` and `spring-boot-starter-web`.

Want to pick up where any of these left off?
