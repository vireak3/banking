# Git clone and Docker setup

- **Created:** 2026-05-25 03:46:14 UTC
- **Updated:** 2026-05-25 08:26:22 UTC
- **Messages:** 46

---

### You

tem-hovireak$ git -v
git version 2.39.5 (Apple Git-154)
AHOLTP1201:~ tem-hovireak$ git clone https://gitlab.amkcambodia.com/amk-bank/mis/si/biz-solution-project.git
Cloning into 'biz-solution-project'...
Username for 'https://gitlab.amkcambodia.com': Tem-Hovireak
Password for 'https://Tem-Hovireak@gitlab.amkcambodia.com':
remote: Enumerating objects: 8201, done.
remote: Counting objects: 100% (666/666), done.
remote: Compressing objects: 100% (551/551), done.
remote: Total 8201 (delta 262), reused 0 (delta 0), pack-reused 7535 (from 1)
Receiving objects: 100% (8201/8201), 40.43 MiB | 4.11 MiB/s, done.
Resolving deltas: 100% (3333/3333), done.
AHOLTP1201:~ tem-hovireak$ docker


where directory I had clone

### Claude

The repo was cloned into your home directory:

```
/Users/tem-hovireak/biz-solution-project
```

Since you ran `git clone` from `~` (home), that's where the `biz-solution-project` folder lives. Just `cd biz-solution-project` to get into it.

### You

I already clone they give me the the docker compose how do I run the project

### Claude

Run these:

```bash
cd ~/biz-solution-project
docker compose up
```

If the project uses an older Docker Compose version, try `docker-compose up` instead.

If there's a `.env.example` file, copy it first:

```bash
cp .env.example .env
```

Then run `docker compose up`. Add `-d` to run in the background (`docker compose up -d`).

If you hit any errors, share them and I can help troubleshoot.

### You

they gave the docker compose file so I need to past it at root directory ?

### Claude

Yes, put the `docker-compose.yml` file in the root of the cloned project:

```
~/biz-solution-project/docker-compose.yml
```

Then from that directory, run it:

```bash
cd ~/biz-solution-project
docker compose up
```

### You

```
services:
  postgresql:
    image: postgres:16.8
    container_name: postgresql
    restart: always
    command: postgres -c 'max_connections=200' -c 'shared_buffers=128MB'
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: root
      POSTGRES_DB: postgres
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
    networks:
      - backend
  redis:
    image: redis/redis-stack-server:latest
    container_name: redis
    restart: on-failure
    ports:
      - "6379:6379"
    volumes:
      - ./data/redis:/data
    environment:
      REDIS_USER: redis
      REDIS_PASSWORD: redis
    networks:
      - backend
  rabbitmq:
    image: rabbitmq:3-management
    container_name: rabbitmq
    restart: on-failure
    ports:
      - "5672:5672"
      - "15672:15672"
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    volumes:
      - ./data/rabbitmq:/var/lib/rabbitmq
    networks:
      - backend
  elasticsearch:
    image: elasticsearch:8.15.5
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=true
      - ELASTIC_PASSWORD=admin123
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"  # Set JVM heap size
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - ./data/elasticsearch:/usr/share/elasticsearch/data
    networks:
      - backend
volumes:
  data:
networks:
  backend:
    driver: bridge
    name: backend
```

I saw they have a lot of service how can this docker file run them all

### Claude

That's the beauty of Docker Compose — one command runs all of them:

```bash
cd ~/biz-solution-project
docker compose up -d
```

This single command will pull and start all 4 services at once: PostgreSQL, Redis, RabbitMQ, and Elasticsearch.

The `-d` flag runs everything in the background so your terminal stays free.

Some useful commands after that:

```bash
# Check if all services are running
docker compose ps

# View logs
docker compose logs

# Logs for a specific service
docker compose logs postgresql

# Stop everything
docker compose down
```

Just make sure Docker Desktop is running on your Mac before you run `docker compose up`.

### You

now its building stuff but there is tons of folder service I don't see them in docker compose does they rely on their own docker file

### Claude

Those other folders are likely the **Spring Boot microservices** (the actual Java application code). They're separate from the `docker-compose.yml` which only sets up the **infrastructure** (database, cache, message queue, search).

The workflow is probably:

1. **`docker compose up -d`** — starts PostgreSQL, Redis, RabbitMQ, Elasticsearch (the infrastructure)
2. **Each Spring Boot service** — you run individually with Maven/Gradle from their own folder

Check if those service folders have their own `Dockerfile` or a `pom.xml`/`build.gradle`:

```bash
ls ~/biz-solution-project/*/Dockerfile
ls ~/biz-solution-project/*/pom.xml
```

If they have `pom.xml` but no `Dockerfile`, you run them locally like:

```bash
cd ~/biz-solution-project/some-service
./mvnw spring-boot:run
```

Or open the whole project in IntelliJ/VS Code and run each service from there.

Ask your team which specific service(s) you need to run — you probably don't need all of them for your work.

### You

now its running docker compose up already so what is the root url to access page

### Claude

From your `docker-compose.yml`, there's no web UI application — only backend infrastructure. But you can access their admin panels:

| Service | URL | Credentials |
|---|---|---|
| RabbitMQ Management | http://localhost:15672 | guest / guest |
| Elasticsearch | http://localhost:9200 | elastic / admin123 |

PostgreSQL and Redis don't have web UIs — you connect via tools:

- **PostgreSQL**: use DBeaver or pgAdmin → `localhost:5432`, user `postgres`, password `root`
- **Redis**: use RedisInsight or CLI → `localhost:6379`

But the actual web application (the Spring Boot services) — you'll need to run those separately as I mentioned. Ask your team which service has the UI and how to start it.

### You

find it in the console

*[Attachment: ]*

### Claude

Everything started successfully. All 4 containers are up and running. You can confirm by checking the key lines in your logs:

- **PostgreSQL**: `database system is ready to accept connections`
- **Redis**: `Ready to accept connections tcp`
- **RabbitMQ**: `Server startup complete; 5 plugins started`
- **Elasticsearch**: `started` and `license ... valid`

Now the next step is to run the actual Spring Boot microservices from the project. Check what service folders exist:

```bash
ls ~/biz-solution-project/
```

Look for folders with `pom.xml` inside them — those are the Spring Boot services you'll need to run separately with `./mvnw spring-boot:run`. Ask your team which one(s) you need for your work.

### You

account                 backoffice-ui           config-server           gateway-server          payroll-service
amk-common-core         bakong-service          customer                junior-service          release.txt
amk-cryptography        bill-service            data                    partner-ui              report-service
auth-service            config-properties       docker-compose.yml      payment                 transfer

### Claude

That's a full microservices project. You'll likely need to start them in this order:

1. **config-server** — all other services depend on it for configuration
2. **gateway-server** — the API gateway / entry point
3. **auth-service** — authentication
4. Then whichever service you're working on

Start with:

```bash
cd ~/biz-solution-project/config-server
./mvnw spring-boot:run
```

Once that's up, in a new terminal:

```bash
cd ~/biz-solution-project/gateway-server
./mvnw spring-boot:run
```

But before doing all that — ask your team these key questions:

- **Which services do you actually need to run** for your task? You probably don't need all of them.
- **What port does the gateway run on?** (check `gateway-server`'s `application.yml` or the config-properties folder — that's your entry URL, likely `http://localhost:8080` or similar)
- **Is there a README or setup guide** in the repo? Check `ls ~/biz-solution-project/*.md`

Also check if there's a shared config:

```bash
ls ~/biz-solution-project/config-properties/
```

That folder likely has the `application.yml` files telling you ports, database names, and service URLs.

### You

account                         card-uat.yml                    loan.yml                        payment-uat.yml                 transfer-prod.yml
application.yml                 card.yml                        notification-prod.yml           payment.yml                     transfer-service
auth-service                    customer                        notification-service            payroll-service                 transfer-uat.yml
backup                          gateway-server                  notification-uat.yml            report-prod.yml                 transfer.yml
bakong-service                  junior-service                  notification.yml                report-service
bill-service                    loan-prod.yml                   online-bill-payment-service     report-uat.yml
card-prod.yml                   loan-uat.yml                    payment-prod.yml                report.yml
ls ~/biz-solution-project/config-properties/

### Claude

Check the `application.yml` for the gateway port and general settings:

```bash
cat ~/biz-solution-project/config-properties/application.yml
cat ~/biz-solution-project/config-properties/gateway-server
```

That'll tell you what port the gateway runs on (your main URL) and how the services connect to each other. Share the output and I can help you figure out the startup order and access URL.

### You

The default interactive shell is now zsh.
To update your account to use zsh, please run `chsh -s /bin/zsh`.
For more details, please visit https://support.apple.com/kb/HT208050.
AHOLTP1201:biz-solution-project tem-hovireak$ cd ~/biz-solution-project/gateway-server
AHOLTP1201:gateway-server tem-hovireak$ ./mvnw spring-boot:run
[INFO] Scanning for projects...
[INFO] 
[INFO] ---------------< org.springframework.boot:gatewayserver >---------------
[INFO] Building Gateway Server 0.0.1-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-compiler-plugin/3.8.1/maven-compiler-plugin-3.8.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-compiler-plugin/3.8.1/maven-compiler-plugin-3.8.1.pom (12 kB at 66 kB/s)
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-plugins/33/maven-plugins-33.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-plugins/33/maven-plugins-33.pom (11 kB at 67 kB/s)
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-compiler-plugin/3.8.1/maven-compiler-plugin-3.8.1.jar
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-compiler-plugin/3.8.1/maven-compiler-plugin-3.8.1.jar (62 kB at 258 kB/s)
[INFO] 
[INFO] >>> spring-boot:3.2.5:run (default-cli) > test-compile @ gatewayserver >>>
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-starter-circuitbreaker-reactor-resilience4j/3.1.2/spring-cloud-starter-circuitbreaker-reactor-resilience4j-3.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-starter-circuitbreaker-reactor-resilience4j/3.1.2/spring-cloud-starter-circuitbreaker-reactor-resilience4j-3.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-circuitbreaker-reactor-resilience4j/3.1.2/spring-cloud-starter-circuitbreaker-reactor-resilience4j-3.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-circuitbreaker-reactor-resilience4j/3.1.2/spring-cloud-starter-circuitbreaker-reactor-resilience4j-3.1.2.pom (5.1 kB at 59 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-starter-circuitbreaker/3.1.2/spring-cloud-starter-circuitbreaker-3.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-starter-circuitbreaker/3.1.2/spring-cloud-starter-circuitbreaker-3.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-circuitbreaker/3.1.2/spring-cloud-starter-circuitbreaker-3.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-circuitbreaker/3.1.2/spring-cloud-starter-circuitbreaker-3.1.2.pom (3.9 kB at 34 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-circuitbreaker/3.1.2/spring-cloud-circuitbreaker-3.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-circuitbreaker/3.1.2/spring-cloud-circuitbreaker-3.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-circuitbreaker/3.1.2/spring-cloud-circuitbreaker-3.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-circuitbreaker/3.1.2/spring-cloud-circuitbreaker-3.1.2.pom (4.7 kB at 67 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-build/4.1.3/spring-cloud-build-4.1.3.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-build/4.1.3/spring-cloud-build-4.1.3.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-build/4.1.3/spring-cloud-build-4.1.3.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-build/4.1.3/spring-cloud-build-4.1.3.pom (50 kB at 568 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-build-dependencies/4.1.3/spring-cloud-build-dependencies-4.1.3.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-build-dependencies/4.1.3/spring-cloud-build-dependencies-4.1.3.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-build-dependencies/4.1.3/spring-cloud-build-dependencies-4.1.3.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-build-dependencies/4.1.3/spring-cloud-build-dependencies-4.1.3.pom (2.9 kB at 27 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/boot/spring-boot-dependencies/3.2.7/spring-boot-dependencies-3.2.7.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/boot/spring-boot-dependencies/3.2.7/spring-boot-dependencies-3.2.7.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/3.2.7/spring-boot-dependencies-3.2.7.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/3.2.7/spring-boot-dependencies-3.2.7.pom (116 kB at 935 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/dropwizard/metrics/metrics-bom/4.2.26/metrics-bom-4.2.26.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/dropwizard/metrics/metrics-bom/4.2.26/metrics-bom-4.2.26.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/dropwizard/metrics/metrics-bom/4.2.26/metrics-bom-4.2.26.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/dropwizard/metrics/metrics-bom/4.2.26/metrics-bom-4.2.26.pom (8.4 kB at 73 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/dropwizard/metrics/metrics-parent/4.2.26/metrics-parent-4.2.26.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/dropwizard/metrics/metrics-parent/4.2.26/metrics-parent-4.2.26.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/dropwizard/metrics/metrics-parent/4.2.26/metrics-parent-4.2.26.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/dropwizard/metrics/metrics-parent/4.2.26/metrics-parent-4.2.26.pom (21 kB at 212 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/infinispan/infinispan-bom/14.0.29.Final/infinispan-bom-14.0.29.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/infinispan/infinispan-bom/14.0.29.Final/infinispan-bom-14.0.29.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/infinispan/infinispan-bom/14.0.29.Final/infinispan-bom-14.0.29.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/infinispan/infinispan-bom/14.0.29.Final/infinispan-bom-14.0.29.Final.pom (25 kB at 162 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/infinispan/infinispan-build-configuration-parent/14.0.29.Final/infinispan-build-configuration-parent-14.0.29.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/infinispan/infinispan-build-configuration-parent/14.0.29.Final/infinispan-build-configuration-parent-14.0.29.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/infinispan/infinispan-build-configuration-parent/14.0.29.Final/infinispan-build-configuration-parent-14.0.29.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/infinispan/infinispan-build-configuration-parent/14.0.29.Final/infinispan-build-configuration-parent-14.0.29.Final.pom (24 kB at 350 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/glassfish/jersey/jersey-bom/3.1.7/jersey-bom-3.1.7.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/glassfish/jersey/jersey-bom/3.1.7/jersey-bom-3.1.7.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/glassfish/jersey/jersey-bom/3.1.7/jersey-bom-3.1.7.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/glassfish/jersey/jersey-bom/3.1.7/jersey-bom-3.1.7.pom (21 kB at 285 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/eclipse/jetty/ee10/jetty-ee10-bom/12.0.10/jetty-ee10-bom-12.0.10.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/eclipse/jetty/ee10/jetty-ee10-bom/12.0.10/jetty-ee10-bom-12.0.10.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/eclipse/jetty/ee10/jetty-ee10-bom/12.0.10/jetty-ee10-bom-12.0.10.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/eclipse/jetty/ee10/jetty-ee10-bom/12.0.10/jetty-ee10-bom-12.0.10.pom (9.3 kB at 103 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/eclipse/jetty/jetty-bom/12.0.10/jetty-bom-12.0.10.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/eclipse/jetty/jetty-bom/12.0.10/jetty-bom-12.0.10.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/eclipse/jetty/jetty-bom/12.0.10/jetty-bom-12.0.10.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/eclipse/jetty/jetty-bom/12.0.10/jetty-bom-12.0.10.pom (14 kB at 232 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/jetbrains/kotlin/kotlin-bom/1.9.24/kotlin-bom-1.9.24.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/jetbrains/kotlin/kotlin-bom/1.9.24/kotlin-bom-1.9.24.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-bom/1.9.24/kotlin-bom-1.9.24.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-bom/1.9.24/kotlin-bom-1.9.24.pom (9.1 kB at 115 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/micrometer/micrometer-bom/1.12.7/micrometer-bom-1.12.7.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/micrometer/micrometer-bom/1.12.7/micrometer-bom-1.12.7.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/micrometer/micrometer-bom/1.12.7/micrometer-bom-1.12.7.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/micrometer/micrometer-bom/1.12.7/micrometer-bom-1.12.7.pom (7.9 kB at 136 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/micrometer/micrometer-tracing-bom/1.2.7/micrometer-tracing-bom-1.2.7.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/micrometer/micrometer-tracing-bom/1.2.7/micrometer-tracing-bom-1.2.7.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/micrometer/micrometer-tracing-bom/1.2.7/micrometer-tracing-bom-1.2.7.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/micrometer/micrometer-tracing-bom/1.2.7/micrometer-tracing-bom-1.2.7.pom (4.5 kB at 48 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-bom/4.1.111.Final/netty-bom-4.1.111.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-bom/4.1.111.Final/netty-bom-4.1.111.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-bom/4.1.111.Final/netty-bom-4.1.111.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-bom/4.1.111.Final/netty-bom-4.1.111.Final.pom (14 kB at 178 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/projectreactor/reactor-bom/2023.0.7/reactor-bom-2023.0.7.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/projectreactor/reactor-bom/2023.0.7/reactor-bom-2023.0.7.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/projectreactor/reactor-bom/2023.0.7/reactor-bom-2023.0.7.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/projectreactor/reactor-bom/2023.0.7/reactor-bom-2023.0.7.pom (4.8 kB at 78 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/amqp/spring-amqp-bom/3.1.6/spring-amqp-bom-3.1.6.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/amqp/spring-amqp-bom/3.1.6/spring-amqp-bom-3.1.6.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/amqp/spring-amqp-bom/3.1.6/spring-amqp-bom-3.1.6.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/amqp/spring-amqp-bom/3.1.6/spring-amqp-bom-3.1.6.pom (3.9 kB at 41 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/batch/spring-batch-bom/5.1.2/spring-batch-bom-5.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/batch/spring-batch-bom/5.1.2/spring-batch-bom-5.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/batch/spring-batch-bom/5.1.2/spring-batch-bom-5.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/batch/spring-batch-bom/5.1.2/spring-batch-bom-5.1.2.pom (3.2 kB at 40 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/data/spring-data-bom/2023.1.7/spring-data-bom-2023.1.7.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/data/spring-data-bom/2023.1.7/spring-data-bom-2023.1.7.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-bom/2023.1.7/spring-data-bom-2023.1.7.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-bom/2023.1.7/spring-data-bom-2023.1.7.pom (5.5 kB at 56 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/spring-framework-bom/6.1.10/spring-framework-bom-6.1.10.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/spring-framework-bom/6.1.10/spring-framework-bom-6.1.10.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/spring-framework-bom/6.1.10/spring-framework-bom-6.1.10.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/spring-framework-bom/6.1.10/spring-framework-bom-6.1.10.pom (5.8 kB at 108 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/integration/spring-integration-bom/6.2.6/spring-integration-bom-6.2.6.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/integration/spring-integration-bom/6.2.6/spring-integration-bom-6.2.6.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/integration/spring-integration-bom/6.2.6/spring-integration-bom-6.2.6.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/integration/spring-integration-bom/6.2.6/spring-integration-bom-6.2.6.pom (10 kB at 114 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/pulsar/spring-pulsar-bom/1.0.7/spring-pulsar-bom-1.0.7.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/pulsar/spring-pulsar-bom/1.0.7/spring-pulsar-bom-1.0.7.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/pulsar/spring-pulsar-bom/1.0.7/spring-pulsar-bom-1.0.7.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/pulsar/spring-pulsar-bom/1.0.7/spring-pulsar-bom-1.0.7.pom (2.7 kB at 42 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/security/spring-security-bom/6.2.5/spring-security-bom-6.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/security/spring-security-bom/6.2.5/spring-security-bom-6.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-bom/6.2.5/spring-security-bom-6.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-bom/6.2.5/spring-security-bom-6.2.5.pom (5.3 kB at 78 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/session/spring-session-bom/3.2.4/spring-session-bom-3.2.4.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/session/spring-session-bom/3.2.4/spring-session-bom-3.2.4.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/session/spring-session-bom/3.2.4/spring-session-bom-3.2.4.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/session/spring-session-bom/3.2.4/spring-session-bom-3.2.4.pom (2.9 kB at 40 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/ws/spring-ws-bom/4.0.11/spring-ws-bom-4.0.11.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/ws/spring-ws-bom/4.0.11/spring-ws-bom-4.0.11.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/ws/spring-ws-bom/4.0.11/spring-ws-bom-4.0.11.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/ws/spring-ws-bom/4.0.11/spring-ws-bom-4.0.11.pom (3.5 kB at 31 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/testcontainers/testcontainers-bom/1.19.8/testcontainers-bom-1.19.8.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/testcontainers/testcontainers-bom/1.19.8/testcontainers-bom-1.19.8.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/testcontainers/testcontainers-bom/1.19.8/testcontainers-bom-1.19.8.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/testcontainers/testcontainers-bom/1.19.8/testcontainers-bom-1.19.8.pom (10 kB at 160 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-starter/4.1.2/spring-cloud-starter-4.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-starter/4.1.2/spring-cloud-starter-4.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter/4.1.2/spring-cloud-starter-4.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter/4.1.2/spring-cloud-starter-4.1.2.pom (5.0 kB at 74 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-circuitbreaker-resilience4j/3.1.1/spring-cloud-circuitbreaker-resilience4j-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-circuitbreaker-resilience4j/3.1.1/spring-cloud-circuitbreaker-resilience4j-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-circuitbreaker-resilience4j/3.1.1/spring-cloud-circuitbreaker-resilience4j-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-circuitbreaker-resilience4j/3.1.1/spring-cloud-circuitbreaker-resilience4j-3.1.1.pom (6.5 kB at 90 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-circuitbreaker/3.1.1/spring-cloud-circuitbreaker-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-circuitbreaker/3.1.1/spring-cloud-circuitbreaker-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-circuitbreaker/3.1.1/spring-cloud-circuitbreaker-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-circuitbreaker/3.1.1/spring-cloud-circuitbreaker-3.1.1.pom (4.7 kB at 56 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-circuitbreaker/2.1.0/resilience4j-circuitbreaker-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-circuitbreaker/2.1.0/resilience4j-circuitbreaker-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-circuitbreaker/2.1.0/resilience4j-circuitbreaker-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-circuitbreaker/2.1.0/resilience4j-circuitbreaker-2.1.0.pom (2.3 kB at 29 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-core/2.1.0/resilience4j-core-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-core/2.1.0/resilience4j-core-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-core/2.1.0/resilience4j-core-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-core/2.1.0/resilience4j-core-2.1.0.pom (2.1 kB at 38 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-timelimiter/2.1.0/resilience4j-timelimiter-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-timelimiter/2.1.0/resilience4j-timelimiter-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-timelimiter/2.1.0/resilience4j-timelimiter-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-timelimiter/2.1.0/resilience4j-timelimiter-2.1.0.pom (2.3 kB at 24 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-spring-boot3/2.1.0/resilience4j-spring-boot3-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-spring-boot3/2.1.0/resilience4j-spring-boot3-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-spring-boot3/2.1.0/resilience4j-spring-boot3-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-spring-boot3/2.1.0/resilience4j-spring-boot3-2.1.0.pom (2.6 kB at 43 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-spring6/2.1.0/resilience4j-spring6-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-spring6/2.1.0/resilience4j-spring6-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-spring6/2.1.0/resilience4j-spring6-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-spring6/2.1.0/resilience4j-spring6-2.1.0.pom (2.8 kB at 36 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-annotations/2.1.0/resilience4j-annotations-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-annotations/2.1.0/resilience4j-annotations-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-annotations/2.1.0/resilience4j-annotations-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-annotations/2.1.0/resilience4j-annotations-2.1.0.pom (2.1 kB at 26 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-consumer/2.1.0/resilience4j-consumer-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-consumer/2.1.0/resilience4j-consumer-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-consumer/2.1.0/resilience4j-consumer-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-consumer/2.1.0/resilience4j-consumer-2.1.0.pom (2.5 kB at 23 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-circularbuffer/2.1.0/resilience4j-circularbuffer-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-circularbuffer/2.1.0/resilience4j-circularbuffer-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-circularbuffer/2.1.0/resilience4j-circularbuffer-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-circularbuffer/2.1.0/resilience4j-circularbuffer-2.1.0.pom (2.1 kB at 38 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-framework-common/2.1.0/resilience4j-framework-common-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-framework-common/2.1.0/resilience4j-framework-common-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-framework-common/2.1.0/resilience4j-framework-common-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-framework-common/2.1.0/resilience4j-framework-common-2.1.0.pom (3.2 kB at 47 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-ratelimiter/2.1.0/resilience4j-ratelimiter-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-ratelimiter/2.1.0/resilience4j-ratelimiter-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-ratelimiter/2.1.0/resilience4j-ratelimiter-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-ratelimiter/2.1.0/resilience4j-ratelimiter-2.1.0.pom (2.3 kB at 30 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-retry/2.1.0/resilience4j-retry-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-retry/2.1.0/resilience4j-retry-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-retry/2.1.0/resilience4j-retry-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-retry/2.1.0/resilience4j-retry-2.1.0.pom (2.3 kB at 30 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-micrometer/2.1.0/resilience4j-micrometer-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-micrometer/2.1.0/resilience4j-micrometer-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-micrometer/2.1.0/resilience4j-micrometer-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-micrometer/2.1.0/resilience4j-micrometer-2.1.0.pom (3.5 kB at 49 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-reactor/2.1.0/resilience4j-reactor-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-reactor/2.1.0/resilience4j-reactor-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-reactor/2.1.0/resilience4j-reactor-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-reactor/2.1.0/resilience4j-reactor-2.1.0.pom (3.4 kB at 56 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/projectreactor/reactor-core/3.6.5/reactor-core-3.6.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/projectreactor/reactor-core/3.6.5/reactor-core-3.6.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/projectreactor/reactor-core/3.6.5/reactor-core-3.6.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/projectreactor/reactor-core/3.6.5/reactor-core-3.6.5.pom (2.1 kB at 30 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/reactivestreams/reactive-streams/1.0.4/reactive-streams-1.0.4.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/reactivestreams/reactive-streams/1.0.4/reactive-streams-1.0.4.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/reactivestreams/reactive-streams/1.0.4/reactive-streams-1.0.4.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/reactivestreams/reactive-streams/1.0.4/reactive-streams-1.0.4.pom (1.1 kB at 19 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/github/resilience4j/resilience4j-bulkhead/2.1.0/resilience4j-bulkhead-2.1.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/github/resilience4j/resilience4j-bulkhead/2.1.0/resilience4j-bulkhead-2.1.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-bulkhead/2.1.0/resilience4j-bulkhead-2.1.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/github/resilience4j/resilience4j-bulkhead/2.1.0/resilience4j-bulkhead-2.1.0.pom (2.3 kB at 35 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/boot/amk-cryptography/2.0.0/amk-cryptography-2.0.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/boot/amk-cryptography/2.0.0/amk-cryptography-2.0.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/boot/amk-cryptography/2.0.0/amk-cryptography-2.0.0.pom
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/micrometer/micrometer-tracing-bridge-brave/1.4.4/micrometer-tracing-bridge-brave-1.4.4.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/micrometer/micrometer-tracing-bridge-brave/1.4.4/micrometer-tracing-bridge-brave-1.4.4.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/micrometer/micrometer-tracing-bridge-brave/1.4.4/micrometer-tracing-bridge-brave-1.4.4.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/micrometer/micrometer-tracing-bridge-brave/1.4.4/micrometer-tracing-bridge-brave-1.4.4.pom (7.2 kB at 114 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/micrometer/micrometer-tracing/1.2.5/micrometer-tracing-1.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/micrometer/micrometer-tracing/1.2.5/micrometer-tracing-1.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/micrometer/micrometer-tracing/1.2.5/micrometer-tracing-1.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/micrometer/micrometer-tracing/1.2.5/micrometer-tracing-1.2.5.pom (5.0 kB at 70 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/micrometer/context-propagation/1.1.1/context-propagation-1.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/micrometer/context-propagation/1.1.1/context-propagation-1.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/micrometer/context-propagation/1.1.1/context-propagation-1.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/micrometer/context-propagation/1.1.1/context-propagation-1.1.1.pom (3.5 kB at 42 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/brave/brave/5.16.0/brave-5.16.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/brave/brave/5.16.0/brave-5.16.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave/5.16.0/brave-5.16.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave/5.16.0/brave-5.16.0.pom (4.7 kB at 67 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/brave/brave-parent/5.16.0/brave-parent-5.16.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/brave/brave-parent/5.16.0/brave-parent-5.16.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-parent/5.16.0/brave-parent-5.16.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-parent/5.16.0/brave-parent-5.16.0.pom (32 kB at 420 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/brave/brave-context-slf4j/5.16.0/brave-context-slf4j-5.16.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/brave/brave-context-slf4j/5.16.0/brave-context-slf4j-5.16.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-context-slf4j/5.16.0/brave-context-slf4j-5.16.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-context-slf4j/5.16.0/brave-context-slf4j-5.16.0.pom (1.6 kB at 27 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/brave/brave-context-parent/5.16.0/brave-context-parent-5.16.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/brave/brave-context-parent/5.16.0/brave-context-parent-5.16.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-context-parent/5.16.0/brave-context-parent-5.16.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-context-parent/5.16.0/brave-context-parent-5.16.0.pom (1.8 kB at 28 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/brave/brave-instrumentation-http/5.16.0/brave-instrumentation-http-5.16.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/brave/brave-instrumentation-http/5.16.0/brave-instrumentation-http-5.16.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-instrumentation-http/5.16.0/brave-instrumentation-http-5.16.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-instrumentation-http/5.16.0/brave-instrumentation-http-5.16.0.pom (1.9 kB at 31 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/brave/brave-instrumentation-parent/5.16.0/brave-instrumentation-parent-5.16.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/brave/brave-instrumentation-parent/5.16.0/brave-instrumentation-parent-5.16.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-instrumentation-parent/5.16.0/brave-instrumentation-parent-5.16.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/brave/brave-instrumentation-parent/5.16.0/brave-instrumentation-parent-5.16.0.pom (3.3 kB at 47 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/aws/brave-propagation-aws/1.2.5/brave-propagation-aws-1.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/aws/brave-propagation-aws/1.2.5/brave-propagation-aws-1.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/aws/brave-propagation-aws/1.2.5/brave-propagation-aws-1.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/aws/brave-propagation-aws/1.2.5/brave-propagation-aws-1.2.5.pom (1.3 kB at 18 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/aws/zipkin-aws-parent/1.2.5/zipkin-aws-parent-1.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/aws/zipkin-aws-parent/1.2.5/zipkin-aws-parent-1.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/aws/zipkin-aws-parent/1.2.5/zipkin-aws-parent-1.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/aws/zipkin-aws-parent/1.2.5/zipkin-aws-parent-1.2.5.pom (26 kB at 257 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/contrib/brave-propagation-w3c/brave-propagation-tracecontext/0.2.0/brave-propagation-tracecontext-0.2.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/contrib/brave-propagation-w3c/brave-propagation-tracecontext/0.2.0/brave-propagation-tracecontext-0.2.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/contrib/brave-propagation-w3c/brave-propagation-tracecontext/0.2.0/brave-propagation-tracecontext-0.2.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/contrib/brave-propagation-w3c/brave-propagation-tracecontext/0.2.0/brave-propagation-tracecontext-0.2.0.pom (5.4 kB at 90 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/zipkin/contrib/brave-propagation-w3c/brave-propagation-w3c-parent/0.2.0/brave-propagation-w3c-parent-0.2.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/zipkin/contrib/brave-propagation-w3c/brave-propagation-w3c-parent/0.2.0/brave-propagation-w3c-parent-0.2.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/zipkin/contrib/brave-propagation-w3c/brave-propagation-w3c-parent/0.2.0/brave-propagation-w3c-parent-0.2.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/zipkin/contrib/brave-propagation-w3c/brave-propagation-w3c-parent/0.2.0/brave-propagation-w3c-parent-0.2.0.pom (25 kB at 421 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-starter-config/4.1.1/spring-cloud-starter-config-4.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-starter-config/4.1.1/spring-cloud-starter-config-4.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-config/4.1.1/spring-cloud-starter-config-4.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-config/4.1.1/spring-cloud-starter-config-4.1.1.pom (4.3 kB at 48 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-starter-bootstrap/4.1.2/spring-cloud-starter-bootstrap-4.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-starter-bootstrap/4.1.2/spring-cloud-starter-bootstrap-4.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-bootstrap/4.1.2/spring-cloud-starter-bootstrap-4.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-bootstrap/4.1.2/spring-cloud-starter-bootstrap-4.1.2.pom (3.9 kB at 62 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-starter-gateway/4.1.2/spring-cloud-starter-gateway-4.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-starter-gateway/4.1.2/spring-cloud-starter-gateway-4.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-gateway/4.1.2/spring-cloud-starter-gateway-4.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-gateway/4.1.2/spring-cloud-starter-gateway-4.1.2.pom (2.6 kB at 39 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-gateway/4.1.2/spring-cloud-gateway-4.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-gateway/4.1.2/spring-cloud-gateway-4.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-gateway/4.1.2/spring-cloud-gateway-4.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-gateway/4.1.2/spring-cloud-gateway-4.1.2.pom (2.7 kB at 38 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-gateway-server/4.1.2/spring-cloud-gateway-server-4.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-gateway-server/4.1.2/spring-cloud-gateway-server-4.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-gateway-server/4.1.2/spring-cloud-gateway-server-4.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-gateway-server/4.1.2/spring-cloud-gateway-server-4.1.2.pom (7.0 kB at 121 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/projectreactor/addons/reactor-extra/3.5.1/reactor-extra-3.5.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/projectreactor/addons/reactor-extra/3.5.1/reactor-extra-3.5.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/projectreactor/addons/reactor-extra/3.5.1/reactor-extra-3.5.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/projectreactor/addons/reactor-extra/3.5.1/reactor-extra-3.5.1.pom (2.0 kB at 36 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/boot/spring-boot-starter-webflux/3.2.5/spring-boot-starter-webflux-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/boot/spring-boot-starter-webflux/3.2.5/spring-boot-starter-webflux-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-webflux/3.2.5/spring-boot-starter-webflux-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-webflux/3.2.5/spring-boot-starter-webflux-3.2.5.pom (2.9 kB at 49 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/boot/spring-boot-starter-reactor-netty/3.2.5/spring-boot-starter-reactor-netty-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/boot/spring-boot-starter-reactor-netty/3.2.5/spring-boot-starter-reactor-netty-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-reactor-netty/3.2.5/spring-boot-starter-reactor-netty-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-reactor-netty/3.2.5/spring-boot-starter-reactor-netty-3.2.5.pom (2.1 kB at 34 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/projectreactor/netty/reactor-netty-http/1.1.18/reactor-netty-http-1.1.18.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/projectreactor/netty/reactor-netty-http/1.1.18/reactor-netty-http-1.1.18.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/projectreactor/netty/reactor-netty-http/1.1.18/reactor-netty-http-1.1.18.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/projectreactor/netty/reactor-netty-http/1.1.18/reactor-netty-http-1.1.18.pom (4.3 kB at 50 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-codec-http/4.1.109.Final/netty-codec-http-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-codec-http/4.1.109.Final/netty-codec-http-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec-http/4.1.109.Final/netty-codec-http-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec-http/4.1.109.Final/netty-codec-http-4.1.109.Final.pom (4.4 kB at 52 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-parent/4.1.109.Final/netty-parent-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-parent/4.1.109.Final/netty-parent-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-parent/4.1.109.Final/netty-parent-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-parent/4.1.109.Final/netty-parent-4.1.109.Final.pom (87 kB at 759 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-common/4.1.109.Final/netty-common-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-common/4.1.109.Final/netty-common-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-common/4.1.109.Final/netty-common-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-common/4.1.109.Final/netty-common-4.1.109.Final.pom (12 kB at 200 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-buffer/4.1.109.Final/netty-buffer-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-buffer/4.1.109.Final/netty-buffer-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-buffer/4.1.109.Final/netty-buffer-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-buffer/4.1.109.Final/netty-buffer-4.1.109.Final.pom (1.6 kB at 20 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-transport/4.1.109.Final/netty-transport-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-transport/4.1.109.Final/netty-transport-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-transport/4.1.109.Final/netty-transport-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-transport/4.1.109.Final/netty-transport-4.1.109.Final.pom (2.2 kB at 26 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-resolver/4.1.109.Final/netty-resolver-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-resolver/4.1.109.Final/netty-resolver-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-resolver/4.1.109.Final/netty-resolver-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-resolver/4.1.109.Final/netty-resolver-4.1.109.Final.pom (1.6 kB at 26 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-codec/4.1.109.Final/netty-codec-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-codec/4.1.109.Final/netty-codec-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec/4.1.109.Final/netty-codec-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec/4.1.109.Final/netty-codec-4.1.109.Final.pom (5.5 kB at 43 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-handler/4.1.109.Final/netty-handler-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-handler/4.1.109.Final/netty-handler-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-handler/4.1.109.Final/netty-handler-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-handler/4.1.109.Final/netty-handler-4.1.109.Final.pom (4.6 kB at 66 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-transport-native-unix-common/4.1.109.Final/netty-transport-native-unix-common-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-transport-native-unix-common/4.1.109.Final/netty-transport-native-unix-common-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-transport-native-unix-common/4.1.109.Final/netty-transport-native-unix-common-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-transport-native-unix-common/4.1.109.Final/netty-transport-native-unix-common-4.1.109.Final.pom (33 kB at 315 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-codec-http2/4.1.109.Final/netty-codec-http2-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-codec-http2/4.1.109.Final/netty-codec-http2-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec-http2/4.1.109.Final/netty-codec-http2-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec-http2/4.1.109.Final/netty-codec-http2-4.1.109.Final.pom (5.2 kB at 58 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-resolver-dns/4.1.109.Final/netty-resolver-dns-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-resolver-dns/4.1.109.Final/netty-resolver-dns-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-resolver-dns/4.1.109.Final/netty-resolver-dns-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-resolver-dns/4.1.109.Final/netty-resolver-dns-4.1.109.Final.pom (3.7 kB at 44 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-codec-dns/4.1.109.Final/netty-codec-dns-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-codec-dns/4.1.109.Final/netty-codec-dns-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec-dns/4.1.109.Final/netty-codec-dns-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec-dns/4.1.109.Final/netty-codec-dns-4.1.109.Final.pom (2.7 kB at 44 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-resolver-dns-native-macos/4.1.109.Final/netty-resolver-dns-native-macos-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-resolver-dns-native-macos/4.1.109.Final/netty-resolver-dns-native-macos-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-resolver-dns-native-macos/4.1.109.Final/netty-resolver-dns-native-macos-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-resolver-dns-native-macos/4.1.109.Final/netty-resolver-dns-native-macos-4.1.109.Final.pom (18 kB at 233 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-resolver-dns-classes-macos/4.1.109.Final/netty-resolver-dns-classes-macos-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-resolver-dns-classes-macos/4.1.109.Final/netty-resolver-dns-classes-macos-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-resolver-dns-classes-macos/4.1.109.Final/netty-resolver-dns-classes-macos-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-resolver-dns-classes-macos/4.1.109.Final/netty-resolver-dns-classes-macos-4.1.109.Final.pom (2.0 kB at 17 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-transport-native-epoll/4.1.109.Final/netty-transport-native-epoll-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-transport-native-epoll/4.1.109.Final/netty-transport-native-epoll-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-transport-native-epoll/4.1.109.Final/netty-transport-native-epoll-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-transport-native-epoll/4.1.109.Final/netty-transport-native-epoll-4.1.109.Final.pom (27 kB at 387 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-transport-classes-epoll/4.1.109.Final/netty-transport-classes-epoll-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-transport-classes-epoll/4.1.109.Final/netty-transport-classes-epoll-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-transport-classes-epoll/4.1.109.Final/netty-transport-classes-epoll-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-transport-classes-epoll/4.1.109.Final/netty-transport-classes-epoll-4.1.109.Final.pom (2.1 kB at 28 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/projectreactor/netty/reactor-netty-core/1.1.18/reactor-netty-core-1.1.18.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/projectreactor/netty/reactor-netty-core/1.1.18/reactor-netty-core-1.1.18.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/projectreactor/netty/reactor-netty-core/1.1.18/reactor-netty-core-1.1.18.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/projectreactor/netty/reactor-netty-core/1.1.18/reactor-netty-core-1.1.18.pom (3.9 kB at 54 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-handler-proxy/4.1.109.Final/netty-handler-proxy-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-handler-proxy/4.1.109.Final/netty-handler-proxy-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-handler-proxy/4.1.109.Final/netty-handler-proxy-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-handler-proxy/4.1.109.Final/netty-handler-proxy-4.1.109.Final.pom (3.6 kB at 42 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/netty/netty-codec-socks/4.1.109.Final/netty-codec-socks-4.1.109.Final.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/netty/netty-codec-socks/4.1.109.Final/netty-codec-socks-4.1.109.Final.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec-socks/4.1.109.Final/netty-codec-socks-4.1.109.Final.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/netty/netty-codec-socks/4.1.109.Final/netty-codec-socks-4.1.109.Final.pom (2.5 kB at 37 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/spring-webflux/6.1.6/spring-webflux-6.1.6.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/spring-webflux/6.1.6/spring-webflux-6.1.6.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/spring-webflux/6.1.6/spring-webflux-6.1.6.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/spring-webflux/6.1.6/spring-webflux-6.1.6.pom (2.6 kB at 37 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/projectlombok/lombok/1.18.32/lombok-1.18.32.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/projectlombok/lombok/1.18.32/lombok-1.18.32.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/projectlombok/lombok/1.18.32/lombok-1.18.32.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/projectlombok/lombok/1.18.32/lombok-1.18.32.pom (1.5 kB at 20 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/boot/spring-boot-starter-security/3.2.5/spring-boot-starter-security-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/boot/spring-boot-starter-security/3.2.5/spring-boot-starter-security-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-security/3.2.5/spring-boot-starter-security-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-security/3.2.5/spring-boot-starter-security-3.2.5.pom (2.7 kB at 34 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/security/spring-security-config/6.2.4/spring-security-config-6.2.4.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/security/spring-security-config/6.2.4/spring-security-config-6.2.4.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-config/6.2.4/spring-security-config-6.2.4.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-config/6.2.4/spring-security-config-6.2.4.pom (2.8 kB at 26 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/security/spring-security-core/6.2.4/spring-security-core-6.2.4.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/security/spring-security-core/6.2.4/spring-security-core-6.2.4.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-core/6.2.4/spring-security-core-6.2.4.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-core/6.2.4/spring-security-core-6.2.4.pom (3.2 kB at 48 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/security/spring-security-web/6.2.4/spring-security-web-6.2.4.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/security/spring-security-web/6.2.4/spring-security-web-6.2.4.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-web/6.2.4/spring-security-web-6.2.4.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/security/spring-security-web/6.2.4/spring-security-web-6.2.4.pom (3.2 kB at 38 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/boot/spring-boot-starter-data-redis-reactive/3.2.5/spring-boot-starter-data-redis-reactive-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/boot/spring-boot-starter-data-redis-reactive/3.2.5/spring-boot-starter-data-redis-reactive-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-data-redis-reactive/3.2.5/spring-boot-starter-data-redis-reactive-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-data-redis-reactive/3.2.5/spring-boot-starter-data-redis-reactive-3.2.5.pom (2.7 kB at 34 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/lettuce/lettuce-core/6.3.2.RELEASE/lettuce-core-6.3.2.RELEASE.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/lettuce/lettuce-core/6.3.2.RELEASE/lettuce-core-6.3.2.RELEASE.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/lettuce/lettuce-core/6.3.2.RELEASE/lettuce-core-6.3.2.RELEASE.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/lettuce/lettuce-core/6.3.2.RELEASE/lettuce-core-6.3.2.RELEASE.pom (7.4 kB at 78 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/data/spring-data-redis/3.2.5/spring-data-redis-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/data/spring-data-redis/3.2.5/spring-data-redis-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-redis/3.2.5/spring-data-redis-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-redis/3.2.5/spring-data-redis-3.2.5.pom (9.7 kB at 151 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/data/build/spring-data-parent/3.2.5/spring-data-parent-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/data/build/spring-data-parent/3.2.5/spring-data-parent-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/data/build/spring-data-parent/3.2.5/spring-data-parent-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/data/build/spring-data-parent/3.2.5/spring-data-parent-3.2.5.pom (40 kB at 516 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/data/build/spring-data-build/3.2.5/spring-data-build-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/data/build/spring-data-build/3.2.5/spring-data-build-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/data/build/spring-data-build/3.2.5/spring-data-build-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/data/build/spring-data-build/3.2.5/spring-data-build-3.2.5.pom (7.2 kB at 86 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/data/spring-data-keyvalue/3.2.5/spring-data-keyvalue-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/data/spring-data-keyvalue/3.2.5/spring-data-keyvalue-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-keyvalue/3.2.5/spring-data-keyvalue-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-keyvalue/3.2.5/spring-data-keyvalue-3.2.5.pom (2.7 kB at 46 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/data/spring-data-commons/3.2.5/spring-data-commons-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/data/spring-data-commons/3.2.5/spring-data-commons-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-commons/3.2.5/spring-data-commons-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/data/spring-data-commons/3.2.5/spring-data-commons-3.2.5.pom (9.9 kB at 100 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/spring-tx/6.1.6/spring-tx-6.1.6.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/spring-tx/6.1.6/spring-tx-6.1.6.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/spring-tx/6.1.6/spring-tx-6.1.6.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/spring-tx/6.1.6/spring-tx-6.1.6.pom (2.2 kB at 13 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/spring-oxm/6.1.6/spring-oxm-6.1.6.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/spring-oxm/6.1.6/spring-oxm-6.1.6.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/spring-oxm/6.1.6/spring-oxm-6.1.6.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/spring-oxm/6.1.6/spring-oxm-6.1.6.pom (2.2 kB at 14 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/spring-context-support/6.1.6/spring-context-support-6.1.6.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/spring-context-support/6.1.6/spring-context-support-6.1.6.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/spring-context-support/6.1.6/spring-context-support-6.1.6.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/spring-context-support/6.1.6/spring-context-support-6.1.6.pom (2.4 kB at 8.8 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/boot/amk-common-core/3.0.0/amk-common-core-3.0.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/boot/amk-common-core/3.0.0/amk-common-core-3.0.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/boot/amk-common-core/3.0.0/amk-common-core-3.0.0.pom
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/jakarta/servlet/jakarta.servlet-api/6.0.0/jakarta.servlet-api-6.0.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/jakarta/servlet/jakarta.servlet-api/6.0.0/jakarta.servlet-api-6.0.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/jakarta/servlet/jakarta.servlet-api/6.0.0/jakarta.servlet-api-6.0.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/jakarta/servlet/jakarta.servlet-api/6.0.0/jakarta.servlet-api-6.0.0.pom (19 kB at 77 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-starter-kubernetes-client-all/3.1.1/spring-cloud-starter-kubernetes-client-all-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-starter-kubernetes-client-all/3.1.1/spring-cloud-starter-kubernetes-client-all-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-kubernetes-client-all/3.1.1/spring-cloud-starter-kubernetes-client-all-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-kubernetes-client-all/3.1.1/spring-cloud-starter-kubernetes-client-all-3.1.1.pom (4.0 kB at 20 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-kubernetes/3.1.1/spring-cloud-kubernetes-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-kubernetes/3.1.1/spring-cloud-kubernetes-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes/3.1.1/spring-cloud-kubernetes-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes/3.1.1/spring-cloud-kubernetes-3.1.1.pom (4.7 kB at 64 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-client-config/3.1.1/spring-cloud-kubernetes-client-config-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-client-config/3.1.1/spring-cloud-kubernetes-client-config-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-client-config/3.1.1/spring-cloud-kubernetes-client-config-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-client-config/3.1.1/spring-cloud-kubernetes-client-config-3.1.1.pom (5.3 kB at 15 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-client-autoconfig/3.1.1/spring-cloud-kubernetes-client-autoconfig-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-client-autoconfig/3.1.1/spring-cloud-kubernetes-client-autoconfig-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-client-autoconfig/3.1.1/spring-cloud-kubernetes-client-autoconfig-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-client-autoconfig/3.1.1/spring-cloud-kubernetes-client-autoconfig-3.1.1.pom (4.2 kB at 34 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-commons/3.1.1/spring-cloud-kubernetes-commons-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-commons/3.1.1/spring-cloud-kubernetes-commons-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-commons/3.1.1/spring-cloud-kubernetes-commons-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-commons/3.1.1/spring-cloud-kubernetes-commons-3.1.1.pom (5.8 kB at 29 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/kubernetes/client-java/19.0.1/client-java-19.0.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/kubernetes/client-java/19.0.1/client-java-19.0.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java/19.0.1/client-java-19.0.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java/19.0.1/client-java-19.0.1.pom (5.3 kB at 12 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/kubernetes/client-java-parent/19.0.1/client-java-parent-19.0.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/kubernetes/client-java-parent/19.0.1/client-java-parent-19.0.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-parent/19.0.1/client-java-parent-19.0.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-parent/19.0.1/client-java-parent-19.0.1.pom (22 kB at 148 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/prometheus/simpleclient_httpserver/0.16.0/simpleclient_httpserver-0.16.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/prometheus/simpleclient_httpserver/0.16.0/simpleclient_httpserver-0.16.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/prometheus/simpleclient_httpserver/0.16.0/simpleclient_httpserver-0.16.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/prometheus/simpleclient_httpserver/0.16.0/simpleclient_httpserver-0.16.0.pom (2.2 kB at 8.7 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/kubernetes/client-java-api/19.0.1/client-java-api-19.0.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/kubernetes/client-java-api/19.0.1/client-java-api-19.0.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-api/19.0.1/client-java-api-19.0.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-api/19.0.1/client-java-api-19.0.1.pom (5.8 kB at 32 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/javax/annotation/javax.annotation-api/1.3.2/javax.annotation-api-1.3.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/javax/annotation/javax.annotation-api/1.3.2/javax.annotation-api-1.3.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/javax/annotation/javax.annotation-api/1.3.2/javax.annotation-api-1.3.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/javax/annotation/javax.annotation-api/1.3.2/javax.annotation-api-1.3.2.pom (14 kB at 126 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/swagger/swagger-annotations/1.6.11/swagger-annotations-1.6.11.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/swagger/swagger-annotations/1.6.11/swagger-annotations-1.6.11.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/swagger/swagger-annotations/1.6.11/swagger-annotations-1.6.11.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/swagger/swagger-annotations/1.6.11/swagger-annotations-1.6.11.pom (6.5 kB at 70 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/swagger/swagger-project/1.6.11/swagger-project-1.6.11.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/swagger/swagger-project/1.6.11/swagger-project-1.6.11.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/swagger/swagger-project/1.6.11/swagger-project-1.6.11.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/swagger/swagger-project/1.6.11/swagger-project-1.6.11.pom (26 kB at 112 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/squareup/okhttp3/okhttp/4.12.0/okhttp-4.12.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/squareup/okhttp3/okhttp/4.12.0/okhttp-4.12.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/squareup/okhttp3/okhttp/4.12.0/okhttp-4.12.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/squareup/okhttp3/okhttp/4.12.0/okhttp-4.12.0.pom (1.8 kB at 15 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/squareup/okio/okio/3.6.0/okio-3.6.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/squareup/okio/okio/3.6.0/okio-3.6.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/squareup/okio/okio/3.6.0/okio-3.6.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/squareup/okio/okio/3.6.0/okio-3.6.0.pom (1.7 kB at 21 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/squareup/okio/okio-jvm/3.6.0/okio-jvm-3.6.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/squareup/okio/okio-jvm/3.6.0/okio-jvm-3.6.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/squareup/okio/okio-jvm/3.6.0/okio-jvm-3.6.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/squareup/okio/okio-jvm/3.6.0/okio-jvm-3.6.0.pom (1.9 kB at 23 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/jetbrains/kotlin/kotlin-stdlib-jdk8/1.9.23/kotlin-stdlib-jdk8-1.9.23.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/jetbrains/kotlin/kotlin-stdlib-jdk8/1.9.23/kotlin-stdlib-jdk8-1.9.23.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-stdlib-jdk8/1.9.23/kotlin-stdlib-jdk8-1.9.23.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-stdlib-jdk8/1.9.23/kotlin-stdlib-jdk8-1.9.23.pom (1.6 kB at 3.2 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/jetbrains/kotlin/kotlin-stdlib/1.9.23/kotlin-stdlib-1.9.23.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/jetbrains/kotlin/kotlin-stdlib/1.9.23/kotlin-stdlib-1.9.23.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-stdlib/1.9.23/kotlin-stdlib-1.9.23.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-stdlib/1.9.23/kotlin-stdlib-1.9.23.pom (2.8 kB at 21 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/jetbrains/annotations/13.0/annotations-13.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/jetbrains/annotations/13.0/annotations-13.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/jetbrains/annotations/13.0/annotations-13.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/jetbrains/annotations/13.0/annotations-13.0.pom (4.9 kB at 34 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/jetbrains/kotlin/kotlin-stdlib-jdk7/1.9.23/kotlin-stdlib-jdk7-1.9.23.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/jetbrains/kotlin/kotlin-stdlib-jdk7/1.9.23/kotlin-stdlib-jdk7-1.9.23.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-stdlib-jdk7/1.9.23/kotlin-stdlib-jdk7-1.9.23.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-stdlib-jdk7/1.9.23/kotlin-stdlib-jdk7-1.9.23.pom (1.4 kB at 14 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/jetbrains/kotlin/kotlin-stdlib-common/1.9.23/kotlin-stdlib-common-1.9.23.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/jetbrains/kotlin/kotlin-stdlib-common/1.9.23/kotlin-stdlib-common-1.9.23.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-stdlib-common/1.9.23/kotlin-stdlib-common-1.9.23.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/jetbrains/kotlin/kotlin-stdlib-common/1.9.23/kotlin-stdlib-common-1.9.23.pom (1.8 kB at 12 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/squareup/okhttp3/logging-interceptor/4.12.0/logging-interceptor-4.12.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/squareup/okhttp3/logging-interceptor/4.12.0/logging-interceptor-4.12.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/squareup/okhttp3/logging-interceptor/4.12.0/logging-interceptor-4.12.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/squareup/okhttp3/logging-interceptor/4.12.0/logging-interceptor-4.12.0.pom (1.9 kB at 29 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/google/code/gson/gson/2.10.1/gson-2.10.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/google/code/gson/gson/2.10.1/gson-2.10.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/google/code/gson/gson/2.10.1/gson-2.10.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/google/code/gson/gson/2.10.1/gson-2.10.1.pom (9.4 kB at 156 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/google/code/gson/gson-parent/2.10.1/gson-parent-2.10.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/google/code/gson/gson-parent/2.10.1/gson-parent-2.10.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/google/code/gson/gson-parent/2.10.1/gson-parent-2.10.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/google/code/gson/gson-parent/2.10.1/gson-parent-2.10.1.pom (13 kB at 165 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/gsonfire/gson-fire/1.8.5/gson-fire-1.8.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/gsonfire/gson-fire/1.8.5/gson-fire-1.8.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/gsonfire/gson-fire/1.8.5/gson-fire-1.8.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/gsonfire/gson-fire/1.8.5/gson-fire-1.8.5.pom (5.9 kB at 70 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/apache/commons/commons-lang3/3.13.0/commons-lang3-3.13.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/apache/commons/commons-lang3/3.13.0/commons-lang3-3.13.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/commons/commons-lang3/3.13.0/commons-lang3-3.13.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/commons/commons-lang3/3.13.0/commons-lang3-3.13.0.pom (31 kB at 153 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/kubernetes/client-java-proto/19.0.1/client-java-proto-19.0.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/kubernetes/client-java-proto/19.0.1/client-java-proto-19.0.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-proto/19.0.1/client-java-proto-19.0.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-proto/19.0.1/client-java-proto-19.0.1.pom (1.5 kB at 25 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/google/protobuf/protobuf-java/3.24.3/protobuf-java-3.24.3.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/google/protobuf/protobuf-java/3.24.3/protobuf-java-3.24.3.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/google/protobuf/protobuf-java/3.24.3/protobuf-java-3.24.3.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/google/protobuf/protobuf-java/3.24.3/protobuf-java-3.24.3.pom (1.6 kB at 25 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/google/protobuf/protobuf-parent/3.24.3/protobuf-parent-3.24.3.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/google/protobuf/protobuf-parent/3.24.3/protobuf-parent-3.24.3.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/google/protobuf/protobuf-parent/3.24.3/protobuf-parent-3.24.3.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/google/protobuf/protobuf-parent/3.24.3/protobuf-parent-3.24.3.pom (9.0 kB at 69 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/google/protobuf/protobuf-bom/3.24.3/protobuf-bom-3.24.3.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/google/protobuf/protobuf-bom/3.24.3/protobuf-bom-3.24.3.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/google/protobuf/protobuf-bom/3.24.3/protobuf-bom-3.24.3.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/google/protobuf/protobuf-bom/3.24.3/protobuf-bom-3.24.3.pom (3.7 kB at 54 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/commons-io/commons-io/2.15.1/commons-io-2.15.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/commons-io/commons-io/2.15.1/commons-io-2.15.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/commons-io/commons-io/2.15.1/commons-io-2.15.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/commons-io/commons-io/2.15.1/commons-io-2.15.1.pom (20 kB at 232 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/apache/commons/commons-parent/65/commons-parent-65.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/apache/commons/commons-parent/65/commons-parent-65.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/commons/commons-parent/65/commons-parent-65.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/commons/commons-parent/65/commons-parent-65.pom (78 kB at 1.1 MB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/commons-io/commons-io/2.14.0/commons-io-2.14.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/commons-io/commons-io/2.14.0/commons-io-2.14.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/commons-io/commons-io/2.14.0/commons-io-2.14.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/commons-io/commons-io/2.14.0/commons-io-2.14.0.pom (20 kB at 299 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/apache/commons/commons-parent/62/commons-parent-62.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/apache/commons/commons-parent/62/commons-parent-62.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/commons/commons-parent/62/commons-parent-62.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/commons/commons-parent/62/commons-parent-62.pom (81 kB at 1.2 MB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/bouncycastle/bcpkix-jdk18on/1.76/bcpkix-jdk18on-1.76.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/bouncycastle/bcpkix-jdk18on/1.76/bcpkix-jdk18on-1.76.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/bouncycastle/bcpkix-jdk18on/1.76/bcpkix-jdk18on-1.76.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/bouncycastle/bcpkix-jdk18on/1.76/bcpkix-jdk18on-1.76.pom (1.6 kB at 21 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/bouncycastle/bcprov-jdk18on/1.76/bcprov-jdk18on-1.76.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/bouncycastle/bcprov-jdk18on/1.76/bcprov-jdk18on-1.76.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/bouncycastle/bcprov-jdk18on/1.76/bcprov-jdk18on-1.76.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/bouncycastle/bcprov-jdk18on/1.76/bcprov-jdk18on-1.76.pom (1.1 kB at 15 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/bouncycastle/bcutil-jdk18on/1.76/bcutil-jdk18on-1.76.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/bouncycastle/bcutil-jdk18on/1.76/bcutil-jdk18on-1.76.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/bouncycastle/bcutil-jdk18on/1.76/bcutil-jdk18on-1.76.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/bouncycastle/bcutil-jdk18on/1.76/bcutil-jdk18on-1.76.pom (1.3 kB at 18 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/bitbucket/b_c/jose4j/0.9.3/jose4j-0.9.3.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/bitbucket/b_c/jose4j/0.9.3/jose4j-0.9.3.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/bitbucket/b_c/jose4j/0.9.3/jose4j-0.9.3.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/bitbucket/b_c/jose4j/0.9.3/jose4j-0.9.3.pom (8.9 kB at 134 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/kubernetes/client-java-extended/19.0.1/client-java-extended-19.0.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/kubernetes/client-java-extended/19.0.1/client-java-extended-19.0.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-extended/19.0.1/client-java-extended-19.0.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-extended/19.0.1/client-java-extended-19.0.1.pom (6.6 kB at 72 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/io/kubernetes/client-java-api-fluent/19.0.1/client-java-api-fluent-19.0.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/io/kubernetes/client-java-api-fluent/19.0.1/client-java-api-fluent-19.0.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-api-fluent/19.0.1/client-java-api-fluent-19.0.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/io/kubernetes/client-java-api-fluent/19.0.1/client-java-api-fluent-19.0.1.pom (1.8 kB at 27 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/github/vladimir-bukhtoyarov/bucket4j-core/7.6.0/bucket4j-core-7.6.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/github/vladimir-bukhtoyarov/bucket4j-core/7.6.0/bucket4j-core-7.6.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/github/vladimir-bukhtoyarov/bucket4j-core/7.6.0/bucket4j-core-7.6.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/github/vladimir-bukhtoyarov/bucket4j-core/7.6.0/bucket4j-core-7.6.0.pom (2.3 kB at 15 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/flipkart/zjsonpatch/zjsonpatch/0.4.14/zjsonpatch-0.4.14.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/flipkart/zjsonpatch/zjsonpatch/0.4.14/zjsonpatch-0.4.14.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/flipkart/zjsonpatch/zjsonpatch/0.4.14/zjsonpatch-0.4.14.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/flipkart/zjsonpatch/zjsonpatch/0.4.14/zjsonpatch-0.4.14.pom (7.2 kB at 98 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/github/ben-manes/caffeine/caffeine/3.1.8/caffeine-3.1.8.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/github/ben-manes/caffeine/caffeine/3.1.8/caffeine-3.1.8.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/github/ben-manes/caffeine/caffeine/3.1.8/caffeine-3.1.8.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/github/ben-manes/caffeine/caffeine/3.1.8/caffeine-3.1.8.pom (2.1 kB at 24 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/checkerframework/checker-qual/3.37.0/checker-qual-3.37.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/checkerframework/checker-qual/3.37.0/checker-qual-3.37.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/checkerframework/checker-qual/3.37.0/checker-qual-3.37.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/checkerframework/checker-qual/3.37.0/checker-qual-3.37.0.pom (2.1 kB at 30 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/google/errorprone/error_prone_annotations/2.21.1/error_prone_annotations-2.21.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/google/errorprone/error_prone_annotations/2.21.1/error_prone_annotations-2.21.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/google/errorprone/error_prone_annotations/2.21.1/error_prone_annotations-2.21.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/google/errorprone/error_prone_annotations/2.21.1/error_prone_annotations-2.21.1.pom (1.8 kB at 29 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/google/errorprone/error_prone_parent/2.21.1/error_prone_parent-2.21.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/google/errorprone/error_prone_parent/2.21.1/error_prone_parent-2.21.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/google/errorprone/error_prone_parent/2.21.1/error_prone_parent-2.21.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/google/errorprone/error_prone_parent/2.21.1/error_prone_parent-2.21.1.pom (13 kB at 200 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-client-discovery/3.1.1/spring-cloud-kubernetes-client-discovery-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-client-discovery/3.1.1/spring-cloud-kubernetes-client-discovery-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-client-discovery/3.1.1/spring-cloud-kubernetes-client-discovery-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-client-discovery/3.1.1/spring-cloud-kubernetes-client-discovery-3.1.1.pom (4.6 kB at 39 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-client-loadbalancer/3.1.1/spring-cloud-kubernetes-client-loadbalancer-3.1.1.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-kubernetes-client-loadbalancer/3.1.1/spring-cloud-kubernetes-client-loadbalancer-3.1.1.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-client-loadbalancer/3.1.1/spring-cloud-kubernetes-client-loadbalancer-3.1.1.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-kubernetes-client-loadbalancer/3.1.1/spring-cloud-kubernetes-client-loadbalancer-3.1.1.pom (4.1 kB at 45 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-starter-loadbalancer/4.1.2/spring-cloud-starter-loadbalancer-4.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-starter-loadbalancer/4.1.2/spring-cloud-starter-loadbalancer-4.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-loadbalancer/4.1.2/spring-cloud-starter-loadbalancer-4.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-starter-loadbalancer/4.1.2/spring-cloud-starter-loadbalancer-4.1.2.pom (4.5 kB at 66 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/cloud/spring-cloud-loadbalancer/4.1.2/spring-cloud-loadbalancer-4.1.2.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/cloud/spring-cloud-loadbalancer/4.1.2/spring-cloud-loadbalancer-4.1.2.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-loadbalancer/4.1.2/spring-cloud-loadbalancer-4.1.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/cloud/spring-cloud-loadbalancer/4.1.2/spring-cloud-loadbalancer-4.1.2.pom (6.9 kB at 110 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/org/springframework/boot/spring-boot-starter-cache/3.2.5/spring-boot-starter-cache-3.2.5.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/org/springframework/boot/spring-boot-starter-cache/3.2.5/spring-boot-starter-cache-3.2.5.pom
Downloading from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-cache/3.2.5/spring-boot-starter-cache-3.2.5.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-starter-cache/3.2.5/spring-boot-starter-cache-3.2.5.pom (2.3 kB at 32 kB/s)
Downloading from gitlab-maven-cryptography: https://gitlab.com/api/v4/projects/59533183/packages/maven/com/stoyanr/evictor/1.0.0/evictor-1.0.0.pom
Downloading from gitlab-maven-common-core: https://gitlab.com/api/v4/projects/59533154/packages/maven/com/stoyanr/evictor/1.0.0/evictor-1.0.0.pom
Downloading from central: https://repo.maven.apache.org/maven2/com/stoyanr/evictor/1.0.0/evictor-1.0.0.pom
Downloaded from central: https://repo.maven.apache.org/maven2/com/stoyanr/evictor/1.0.0/evictor-1.0.0.pom (7.8 kB at 107 kB/s)
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  04:32 min
[INFO] Finished at: 2026-05-25T11:08:20+07:00
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal on project gatewayserver: Could not resolve dependencies for project org.springframework.boot:gatewayserver:jar:0.0.1-SNAPSHOT: Failed to collect dependencies at org.springframework.boot:amk-cryptography:jar:2.0.0: Failed to read artifact descriptor for org.springframework.boot:amk-cryptography:jar:2.0.0: The following artifacts could not be resolved: org.springframework.boot:amk-cryptography:pom:2.0.0 (absent): Could not transfer artifact org.springframework.boot:amk-cryptography:pom:2.0.0 from/to gitlab-maven-cryptography (https://gitlab.com/api/v4/projects/59533183/packages/maven): status code: 401, reason phrase: Unauthorized (401) -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException
AHOLTP1201:gateway-server tem-hovireak$

### Claude

The build failed because it can't download `amk-cryptography` and `amk-common-core` from your company's private GitLab Maven registry — you're getting **401 Unauthorized**.

You need to add your GitLab credentials. Create or edit `~/.m2/settings.xml`:

```xml
<settings>
  <servers>
    <server>
      <id>gitlab-maven-cryptography</id>
      <configuration>
        <httpHeaders>
          <property>
            <name>Private-Token</name>
            <value>YOUR_GITLAB_TOKEN</value>
          </property>
        </httpHeaders>
      </configuration>
    </server>
    <server>
      <id>gitlab-maven-common-core</id>
      <configuration>
        <httpHeaders>
          <property>
            <name>Private-Token</name>
            <value>YOUR_GITLAB_TOKEN</value>
          </property>
        </httpHeaders>
      </configuration>
    </server>
  </servers>
</settings>
```

To get your token, go to GitLab → **Settings → Access Tokens** → create one with `read_api` scope.

Ask your team — they might already have a shared token or a `settings.xml` template for this project. Then retry `./mvnw spring-boot:run`.

### You

in config-properties and auth-service and auth-service.yml 
we need to make posgrest db but error as in picture

```
spring:
  datasource:
    url: ${AUTH_SERVICE_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_auth_service}
    username: ${AUTH_DATABASE_USERNAME:postgres}
    password: ${AUTH_DATABASE_PASSWORD:root}
    driver-class-name: org.postgresql.Driver
    hikari:
      driver-class-name: org.postgresql.Driver
      username: ${AUTH_DATABASE_USERNAME:postgres}
      password: ${AUTH_DATABASE_PASSWORD:root}
      pool-name: SpringBootHikariCP
      maximum-pool-size: ${AUTH_SERVICE_CONNECTION_POOL_SIZE:50}
      minimum-idle: 10
      idle-timeout: 60000
      connection-timeout: 60000
      leak-detection-threshold: 60000
      connection-test-query: "SELECT 1"

    flyway:
      enabled: true
      group: true
      locations: classpath:/db/migration
      out-of-order: true
      validate-on-migrate: false

    jpa:
      database: POSTGRESQL
      show-sql: false

    dbcp2:
      pool-prepared-statements: true

notification:
  template: Dear Mr./Ms./Mrs. [username],\n\nYou have received a new approval request related to [function_name] that requires your attention.\n\nClick here to log in:\n\nAMK Business Solution\n\nBest regards,\nAMK Business Solution
```

### Claude

The database `amk_auth_service` doesn't exist yet. Your Docker Compose only created the default `postgres` database. You need to create it manually.

Run this:

```bash
docker exec -it postgresql psql -U postgres -c "CREATE DATABASE amk_auth_service;"
```

Check the other service config files too — they likely need their own databases as well. You can create them all at once:

```bash
docker exec -it postgresql psql -U postgres -c "CREATE DATABASE amk_auth_service;"
docker exec -it postgresql psql -U postgres -c "CREATE DATABASE amk_account_service;"
docker exec -it postgresql psql -U postgres -c "CREATE DATABASE amk_payment_service;"
```

To find all the database names you need, run:

```bash
grep -r "jdbc:postgresql" ~/biz-solution-project/config-properties/ | grep -oP '5432/\K[a-z_]+'
```

That will list every database name referenced across all service configs. Create each one the same way.

### You

we make it in pgadmin

### Claude

Nice, that works too. In pgAdmin:

1. Connect to `localhost:5432` with user `postgres`, password `root`
2. Right-click **Databases** → **Create** → **Database**
3. Name it `amk_auth_service` → **Save**

Repeat for any other databases the services need. Run this to find all the database names:

```bash
grep -r "5432/" ~/biz-solution-project/config-properties/ | grep -oP '5432/\K[a-zA-Z_]+'
```

Then create each one in pgAdmin the same way.

### You

grep -r "5432/" ~/biz-solution-project/config-properties/ | grep -oP '5432/\K[a-zA-Z_]+'
grep: invalid option -- P
usage: grep [-abcdDEFGHhIiJLlMmnOopqRSsUVvwXxZz] [-A num] [-B num] [-C[num]]
	[-e pattern] [-f file] [--binary-files=value] [--color=when]
	[--context[=num]] [--directories=action] [--label] [--line-buffered]
	[--null] [pattern] [file ...]

### Claude

Mac's `grep` doesn't support `-P`. Use this instead:

```bash
grep -r "5432/" ~/biz-solution-project/config-properties/ | sed 's/.*5432\///' | sed 's/[^a-zA-Z_].*//'
```

Or simpler:

```bash
grep -r "jdbc:postgresql" ~/biz-solution-project/config-properties/
```

This will show you all the raw connection strings so you can see every database name you need to create.

### You

AHOLTP1201:~ tem-hovireak$ grep -r "jdbc:postgresql" ~/biz-solution-project/config-properties/
/Users/tem-hovireak/biz-solution-project/config-properties//bakong-service/bakong-service.yml:    url: ${BAKONG_SERVICE_FLYWAY_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_bakong_service}
/Users/tem-hovireak/biz-solution-project/config-properties//online-bill-payment-service/online-bill-payment-service.yml:    url: ${BILL_PAYMENT_FLYWAY_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_payment_service}
/Users/tem-hovireak/biz-solution-project/config-properties//junior-service/junior-service.yml:    url: ${JUNIOR_SERVICE_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_junior_service}
/Users/tem-hovireak/biz-solution-project/config-properties//account/account.yml:    url: ${ACCOUNT_SERVICE_FLYWAY_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_account_service}
/Users/tem-hovireak/biz-solution-project/config-properties//backup/auth-service-prod.yml:    url: jdbc:postgresql://192.168.102.243:5432/billerportal
/Users/tem-hovireak/biz-solution-project/config-properties//backup/auth-service-uat.yml:    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://192.168.100.137:5432/billerportal}
/Users/tem-hovireak/biz-solution-project/config-properties//backup/amk-backoffice-api-uat.yml:    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://192.168.100.137:5432/billerportal}
/Users/tem-hovireak/biz-solution-project/config-properties//backup/amk-backoffice-api.yml:    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://192.168.100.137:5432/billerportal}
/Users/tem-hovireak/biz-solution-project/config-properties//backup/gatewayserver.yml:    url: jdbc:postgresql://localhost:5432/billerportal
/Users/tem-hovireak/biz-solution-project/config-properties//backup/auth-service-dev.yml:    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/billerportal}
/Users/tem-hovireak/biz-solution-project/config-properties//backup/amk-backoffice-api-dev.yml:    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/billerportal}
/Users/tem-hovireak/biz-solution-project/config-properties//backup/gatewayserver-prod.yml:    url: jdbc:postgresql://192.168.100.137:5432/billerportal
/Users/tem-hovireak/biz-solution-project/config-properties//backup/gatewayserver-uat.yml:    url: jdbc:postgresql://192.168.100.137:5432/billerportal
/Users/tem-hovireak/biz-solution-project/config-properties//auth-service/auth-service.yml:    url: ${AUTH_SERVICE_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_auth_service}
/Users/tem-hovireak/biz-solution-project/config-properties//transfer-service/transfer-service.yml:    url: ${TRANSFER_SERVICE_FLYWAY_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_transfer_service}
/Users/tem-hovireak/biz-solution-project/config-properties//customer/customer.yml:    url: ${CUSTOMER_SERVICE_FLYWAY_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_customer_service}
/Users/tem-hovireak/biz-solution-project/config-properties//payroll-service/payroll-service.yml:    url: ${PAYROLL_SERVICE_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_payroll_service}
AHOLTP1201:~ tem-hovireak$

### Claude

Here are all the databases you need to create in pgAdmin (ignoring the backup/prod/uat ones):

1. `amk_auth_service`
2. `amk_account_service`
3. `amk_bakong_service`
4. `amk_payment_service`
5. `amk_junior_service`
6. `amk_transfer_service`
7. `amk_customer_service`
8. `amk_payroll_service`

Or do it all at once via terminal:

```bash
for db in amk_auth_service amk_account_service amk_bakong_service amk_payment_service amk_junior_service amk_transfer_service amk_customer_service amk_payroll_service; do
  docker exec -it postgresql psql -U postgres -c "CREATE DATABASE $db;"
done
```

Then retry starting your service.

### You

now I just need amk_auth_service guide me how to create it database

### Claude

In pgAdmin:

1. Right-click **Servers** → **Register** → **Server**
2. **General** tab: Name it anything like `Local Docker`
3. **Connection** tab:
   - Host: `localhost`
   - Port: `5432`
   - Username: `postgres`
   - Password: `root`
   - Click **Save**

4. Expand the server → right-click **Databases** → **Create** → **Database**
5. Database name: `amk_auth_service`
6. Owner: `postgres`
7. Click **Save**

Done. Now retry starting auth-service.

### You

so now its match datasource:
  url: ${AUTH_SERVICE_DATASOURCE_URL:jdbc:postgresql://localhost:5432/amk_auth_service}
  username: ${AUTH_DATABASE_USERNAME:postgres}
  password: ${AUTH_DATABASE_PASSWORD:root}

### Claude

Yes, it matches perfectly:

- **Host**: `localhost:5432` → your Docker PostgreSQL
- **Database**: `amk_auth_service` → the one you just created
- **Username**: `postgres` → matches
- **Password**: `root` → matches

Go ahead and start the auth-service:

```bash
cd ~/biz-solution-project/auth-service
./mvnw spring-boot:run
```

### You

help me run auth service now

### Claude

```bash
cd ~/biz-solution-project/auth-service
./mvnw spring-boot:run
```

But remember — auth-service likely needs **config-server** running first (it pulls its config from there). So start config-server first in one terminal:

```bash
cd ~/biz-solution-project/config-server
./mvnw spring-boot:run
```

Wait until it says "Started" in the logs, then open a **new terminal** and run:

```bash
cd ~/biz-solution-project/auth-service
./mvnw spring-boot:run
```

### You

HOLTP1201:auth-service tem-hovireak$ cd ~/biz-solution-project/auth-service
AHOLTP1201:auth-service tem-hovireak$ ./mvnw spring-boot:run
bash: ./mvnw: No such file or directory

### Claude

The auth-service doesn't have its own Maven wrapper. Check if it has a `pom.xml` and use the one from the root project:

```bash
cd ~/biz-solution-project
./mvnw -pl auth-service spring-boot:run
```

Or if that doesn't work, check if you have Maven installed:

```bash
mvn --version
```

If Maven is installed, just run:

```bash
cd ~/biz-solution-project/auth-service
mvn spring-boot:run
```

### You

$ mvn --version
bash: mvn: command not found

### Claude

You need to install Maven. On Mac, the easiest way is with Homebrew:

```bash
brew install maven
```

Once done, verify it:

```bash
mvn --version
```

Then run auth-service:

```bash
cd ~/biz-solution-project/auth-service
mvn spring-boot:run
```

If you don't have Homebrew installed, use the root project's wrapper instead:

```bash
cd ~/biz-solution-project
./mvnw -pl auth-service spring-boot:run
```

### You

but its can run other service with mvn

### Claude

Right, the `./mvnw` wrapper exists in the root project. So just use it from there:

```bash
cd ~/biz-solution-project
./mvnw -pl auth-service spring-boot:run
```

### You

the problem mvn is not recognize also we can't install anything we are not admin

### Claude

No problem. Use the Maven wrapper from the root project:

```bash
cd ~/biz-solution-project
./mvnw -pl auth-service spring-boot:run
```

This uses the `./mvnw` file in the root `biz-solution-project` folder — no need to install Maven.

### You

```
package kh.com.amkcambodia.amkauthservice.configuration;

import kh.com.amkcambodia.amkcryptography.keystore.InternalKeyStore;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;
```

this one amkauthservice I see in directory why its unknown in authservice

### Claude

The `amk-cryptography` library is the one that failed to download earlier (401 Unauthorized from GitLab). That's why `InternalKeyStore` is unresolved.

You still need to fix the GitLab Maven credentials. Create this file:

```bash
nano ~/.m2/settings.xml
```

Paste this:

```xml
<settings>
  <servers>
    <server>
      <id>gitlab-maven-cryptography</id>
      <configuration>
        <httpHeaders>
          <property>
            <name>Private-Token</name>
            <value>YOUR_GITLAB_TOKEN</value>
          </property>
        </httpHeaders>
      </configuration>
    </server>
    <server>
      <id>gitlab-maven-common-core</id>
      <configuration>
        <httpHeaders>
          <property>
            <name>Private-Token</name>
            <value>YOUR_GITLAB_TOKEN</value>
          </property>
        </httpHeaders>
      </configuration>
    </server>
  </servers>
</settings>
```

Ask your team for the GitLab access token (or create one at GitLab → **Preferences** → **Access Tokens** with `read_api` scope). Replace `YOUR_GITLAB_TOKEN` with it.

Without this, `amk-cryptography` and `amk-common-core` can't be downloaded, and the project won't compile.

### You

how to force IntelliJ to scan again for dependency

### Claude

In IntelliJ:

1. Right-click on `pom.xml` → **Maven** → **Reimport** (or **Reload Project**)

Or use the shortcut:

2. Open the **Maven** tab (right side panel) → click the **Reload** button (🔄 icon at the top)

Or force a full refresh:

3. **File** → **Invalidate Caches** → check **Clear file system cache and Local History** → **Invalidate and Restart**

If it still shows errors after restart, try from terminal:

```bash
cd ~/biz-solution-project
./mvnw -pl auth-service dependency:resolve
```

This forces Maven to re-download all dependencies.
