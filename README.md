# Rinha de Backend 2025 - Submission

## About the Project

In this second Rinha de Backend 2025 submission, I used a Go reverse proxy to distribute payment requests between two Java 21 instances. The proxy waits for the API response. The API handles payments asynchronously and checks the availability of both the default and fallback processors.

---

## Technologies Used

* **Language:** Java 21 + Go
* **Framework:** Spring Boot + WebFlux
* **Load Balancer:** Go (developed by me)
* **Storage:** Redis
* **Messaging:** Redis
* **Serialization:** Kryo
* **Scheduling:** ShedLock
* **Native Build:** GraalVM

---

## Source Code Repository

[https://github.com/rafaelviefe/payment-intermediary](https://github.com/rafaelviefe/payment-intermediary)

---

## Running locally

The root Compose file starts Redis, two Java API instances and the Go load balancer on port 9999. It expects a Linux x86-64 native executable at `pagamentos/target/pagamentos` and an external Docker network named `payment-processor`.

With the executable in place, run these commands from the repository root to start the external processors first, then the intermediary.

```bash
docker compose -f payment-processors/docker-compose.yml up -d
docker compose up --build
```

---

## Notes

The focus of this project was not just performance, but also learning: from writing a load balancer from scratch to using virtual threads and native binaries with GraalVM. It was a great exercise in integrating technologies and optimizing resources.
