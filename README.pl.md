# NovaBank i NovaTech Shop

[![Java 25](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)](pom.xml)
[![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?logo=springboot&logoColor=white)](pom.xml)
[![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)](docker-compose.demo.yaml)
[![Redis 7.4](https://img.shields.io/badge/Redis-7.4-DC382D?logo=redis&logoColor=white)](docker-compose.demo.yaml)
[![Docker Compose](https://img.shields.io/badge/Docker-Demo%201%20komend%C4%85-2496ED?logo=docker&logoColor=white)](docker-compose.demo.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) | [Polski](README.pl.md)

Edukacyjny projekt demonstracyjny składający się z dwóch zintegrowanych aplikacji Spring Boot 4 oraz lokalnego panelu operatorskiego DevOps:

- **NovaBank** (`:8080`) — aplikacja bankowa z kontami, przelewami zwykłymi i zaplanowanymi, kartami demo, kantorem wielowalutowym, historią operacji, 2FA/TOTP, eksportem PDF oraz panelem audytowym administratora;
- **NovaTech Shop** (`:8081`) — sklep internetowy z katalogiem produktów, niezależnym kontem klienta, koszykiem, zamówieniami, idempotentną autoryzacją płatności przez NovaBank (lub Stripe Sandbox) oraz refundacjami;
- **NovaBank Control Center** (`:18110`, opcjonalny panel lokalny) — konsola operatorska do pracy DEV/TEST/PROD-like (zarządzanie sekretami, Vault AppRole/rotacja Secret ID, backupy/DR, weryfikacja odtwarzania TOTP, audyty bezpieczeństwa/obciążenia i uzgadnianie płatności).

> **Zakres projektu:** Projekt demonstruje integrację usług, idempotentność płatności, sesje rozproszone, migracje baz danych, testy automatyczne i monitoring. Nie jest prawdziwym bankiem, operatorem płatności ani gotowym systemem produkcyjnym.

---

## Szybki start

Wybierz jeden z dwóch niezależnych trybów uruchomienia (zatrzymaj jeden przed uruchomieniem drugiego, aby uniknąć konfliktu portów `8080`, `8081`, `5300`, `5400`, `6379`).

### Opcja 1 (zalecana do szybkiego przeglądu): Demo w Dockerze (1 komenda)

Uruchamia **obie aplikacje Spring Boot + 2× PostgreSQL 18 + Redis 7.4 + Mailpit** w izolowanych kontenerach — **bez instalowania JDK 25, Mavena, Pythona ani WSL**, wystarczy Docker Engine + Docker Compose:

```bash
docker compose -f docker-compose.demo.yaml up --build
```

- Korzysta z osobnych wolumenów demo (`novabank_demo_*`) i syntetycznej konfiguracji lokalnej, więc nigdy nie narusza danych DEV.
- Automatycznie wykonuje wszystkie migracje Flyway (31 bank + 17 sklep) oraz zakłada konto rozliczeniowe sklepu (`10000000000000000000000001`), dzięki czemu cały proces zakupu i płatności działa od razu po starcie.
- Pierwsze budowanie pobiera zależności Maven wewnątrz kontenera budującego (~2–3 min); kolejne uruchomienia trwają ok. 30–40 sekund.
- Jeśli któryś z domyślnych portów jest zajęty na hoście, można go nadpisać zmienną (np. `DEMO_SHOP_PORT=18081 docker compose -f docker-compose.demo.yaml up --build`).
- Zatrzymanie i usunięcie kontenerów oraz wolumenów demo:

```bash
docker compose -f docker-compose.demo.yaml down -v
```

**Domyślne adresy demo:**

| Usługa | Adres |
|---|---|
| NovaBank (logowanie i panel klienta) | <http://localhost:8080/login> |
| Panel administratora NovaBank | <http://localhost:8080/admin> (wymaga roli `ADMIN`) |
| NovaTech Shop | <http://localhost:8081/novatech_shop.html> |
| Mailpit (lokalna skrzynka / linki aktywacyjne) | <http://localhost:18026> |
| Actuator NovaBank | <http://localhost:8082/actuator/health> |
| Actuator NovaTech Shop | <http://localhost:8083/actuator/health> |

> **Przetestuj pełną płatność w 2 minuty:** zarejestruj konto w NovaBank (`/register`, saldo startowe `10 000 zł`), aktywuj je linkiem z Mailpit (`:18026`), a następnie zarejestruj się w NovaTech Shop (`:8081`), dodaj produkt do koszyka i opłać zamówienie przez NovaBank.

### Opcja 2 (opcjonalna — pełny tryb DEV / operatorski): Lokalne Control Center

Aby przetestować pełny panel operatorski (konfigurację sekretów DEV, integrację z HashiCorp Vault, backupy/DR, rotację kluczy TOTP, uzgadnianie płatności oraz testy obciążeniowe i bezpieczeństwa), uruchom Control Center lokalnie na hoście (wymaga WSL 2/Linux/macOS, Python 3.10+, JDK 25 i Dockera):

```bash
bash ./scripts/start.sh
```

Panel otwiera się pod `http://127.0.0.1:18110` (menu CLI: `bash ./scripts/start.sh --cli`). W WSL używaj skryptów `.sh`, nie `.ps1`.

- **Konfiguracja DEV i sekrety:** zarządza plikami `.novabank/env/project.env` oraz `.novabank/env/dev.env` poza Git (katalog `.novabank/` jest ignorowany).
- **Salda DEV i uzgadnianie płatności:** audytowane, idempotentne korekty sald PLN oraz obsługa spraw płatności historycznych.
- **Vault i procedury PROD-like:** status, AppRole/rotacja Secret ID, lokalne keystore TLS oraz buildy PROD wymagające wpisania słowa `PROD` (wyłącznie lokalny HTTPS Vault; sekrety nigdy nie trafiają do historii zadań).
- **Powiadomienia i diagnostyka:** zbiera logi WARN/ERROR aplikacji i zadań panelu, wspiera przełącznik PL/EN. Szczegóły: [Control Center w instrukcji głównej](docs/General_Instruction.pl.md#control-center).

---

## Architektura

```mermaid
flowchart TB
    User["Przeglądarka / Klient"]
    Bank["NovaBank :8080\nSpring Boot 4.1 · JPA · Flyway · Spring Security"]
    Shop["NovaTech Shop :8081\nSpring Boot 4.1 · JDBC · Flyway · Spring Security"]
    BankDB[("PostgreSQL 18\nbankdb :5300")]
    ShopDB[("PostgreSQL 18\nshopdb :5400")]
    Redis[("Redis 7.4\nSesje i Rate Limiting :6379")]
    Mailpit["Mailpit\nSMTP :11026 · WWW :18026"]
    Obs["Actuator :8082 / :8083\nPrometheus · Grafana · Alertmanager"]

    User -->|Panel bankowy i autoryzacja płatności| Bank
    User -->|Sklep i koszyk| Shop
    Shop -->|API autoryzacji, statusu i refundacji| Bank
    Bank --> BankDB
    Bank --> Redis
    Bank --> Mailpit
    Shop --> ShopDB
    Shop --> Redis
    Bank -.->|Metryki| Obs
    Shop -.->|Metryki| Obs
```

Bank korzysta z PostgreSQL, JPA, Flyway, Spring Security i sesji przechowywanych w Redisie. Sklep korzysta z PostgreSQL/JDBC, Flyway, Spring Security oraz sesji JDBC, a Redis wspiera ograniczanie liczby żądań i dane pomocnicze. Profil produkcyjny pobiera sekrety z HashiCorp Vault.

---

## Podgląd aplikacji

### NovaBank — Dashboard i logowanie

![Dashboard klienta NovaBank](scripts/control-center/guide/guide-assets/bank-dashboard.png)

![Ekran logowania NovaBank](scripts/control-center/guide/guide-assets/bank-login.png)

### NovaTech Shop — Sklep internetowy

![Strona główna NovaTech Shop](scripts/control-center/guide/guide-assets/shop-home.png)

### Administracja, Control Center i monitoring

![Panel administratora NovaBank](scripts/control-center/guide/guide-assets/admin-overview.png)

![NovaBank Control Center](scripts/control-center/guide/guide-assets/control-center.png)

![Dashboard Grafana](scripts/control-center/guide/guide-assets/grafana.png)

---

## Najważniejsze funkcje

**NovaBank:**
- rejestracja z weryfikacją e-mail, logowanie, zmiana hasła i historia logowań;
- konta bankowe, salda, przelewy zwykłe i zaplanowane oraz zapisani odbiorcy;
- karty demonstracyjne, płatności online, refundacje i idempotentna autoryzacja płatności sklepu;
- wymiana walut, limity użytkownika, rozproszony rate limiting oraz 2FA/TOTP (szyfrowanie AES-GCM z keyringiem i rotacją kluczy);
- audyt administracyjny, retencja danych technicznych i eksport potwierdzeń do PDF.

**NovaTech Shop:**
- katalog produktów (30+ pozycji), konta klientów, adresy dostawy i koszyk;
- zamówienia, płatności przez NovaBank lub Stripe Sandbox oraz refundacje;
- trwałe próby płatności, automatyczne uzgadnianie statusu z bankiem i podpisane webhooki operatora płatności;
- niezależne uwierzytelnianie klientów i ochrona CSRF.

---

## Technologie

- **Backend:** Java 25, Spring Boot 4.1.0, Spring Security, Spring Data JPA / JDBC, Spring Session, Thymeleaf, Maven Wrapper;
- **Dane i komunikacja:** PostgreSQL 18 (osobna baza na usługę), Flyway (31 migracji banku + 17 sklepu), Redis 7.4, Mailpit;
- **Monitoring i dokumentacja API:** Spring Boot Actuator, Micrometer, Prometheus, Grafana, Alertmanager, Springdoc OpenAPI;
- **Bezpieczeństwo i testy:** JUnit 5, Testcontainers, testy HTTP E2E, skany Gitleaks i OSV w GitHub Actions, HashiCorp Vault (`prod`), wieloetapowe obrazy Docker uruchamiane jako non-root (`USER 10001`).

---

## Ręczne uruchomienie DEV (bez Docker Demo)

Praca lokalna na hoście wymaga JDK 25, Docker Engine z Docker Compose, Git, Bash/`curl`/`jq`, a na Windowsie WSL 2 z Pythonem 3.10+ i JDK 25.

1. Wygeneruj dwa pliki DEV przez `bash ./scripts/start.sh` (**Konfiguracja DEV**) albo w WSL:
   ```bash
   python3 -B scripts/control-center/web/dev_env_layout.py prepare
   ```
   `project.env` przechowuje niewrażliwe ustawienia infrastruktury, a `dev.env` — lokalne hasła i klucze DEV (nie kopiuj historycznego `.env.example` w całości do `project.env`).
2. Uruchom kontenery infrastruktury:
   ```bash
   docker compose --env-file .novabank/env/project.env --env-file .novabank/env/dev.env up -d postgres shop-postgres redis mailpit
   docker compose --env-file .novabank/env/project.env --env-file .novabank/env/dev.env ps
   ```
3. Zbuduj i uruchom aplikacje w profilu `dev` z poziomu Control Center, IntelliJ IDEA albo skryptu `.\scripts\start-dev.ps1` (zatrzymanie: `.\scripts\stop-dev.ps1`). Porty infrastruktury są wystawione wyłącznie na `127.0.0.1` (`5300`, `5400`, `6379`, `11026`, `18026`).

### Odblokowanie uprawnień administratora

Rejestracja przez formularz tworzy konto z rolą `USER`. Aby odblokować `/admin`:

1. Zarejestruj konto na `/register` i aktywuj je linkiem ze skrzynki Mailpit (<http://localhost:18026>).
2. Nadaj rolę `ADMIN`:
   - **W trybie Docker Demo:**
     ```bash
     docker exec -it novabank-demo-postgres psql -U bankuser -d bankdb -c "UPDATE users SET role = 'ADMIN' WHERE email = 'twoj_email@example.test';"
     ```
     (Albo podaj `DEMO_ADMIN_EMAIL=twoj_email@example.test` przy uruchamianiu `docker-compose.demo.yaml`.)
   - **W trybie DEV:** ustaw `ADMIN_EMAIL=twoj_email@example.test` w `.novabank/env/dev.env` i zrestartuj bank, lub wykonaj ten sam SQL na kontenerze `bank-postgres`.
3. Wyloguj się, zaloguj ponownie i otwórz <http://localhost:8080/admin>. Szczegóły: [docs/General_Instruction.pl.md](docs/General_Instruction.pl.md#42-administrator-banku).

---

## Profile Spring

- **`dev`** — codzienna praca lokalna z `.novabank/env/*.env`, lokalnymi bazami, Redisem i HTTP (bez Vault i Stripe).
- **`test`** — testy automatyczne z izolowanymi kontenerami Testcontainers (PostgreSQL i Redis).
- **`prod`** — wymaga zewnętrznego menedżera sekretów (HashiCorp Vault + AppRole), TLS i bezpiecznych cookies.

---

## Testy i CI/CD

Testy podzielono konwencją Maven (`*Test.java` — szybkie testy jednostkowe bez Dockera; `*IT.java` — testy integracyjne z Testcontainers przez Failsafe):

```bash
# Testy jednostkowe (bez Dockera)
./mvnw -Punit-tests test
./mvnw -f shop-app/pom.xml -Punit-tests test

# Testy integracyjne (wymaga Docker Engine)
./mvnw -Pintegration-tests verify
./mvnw -f shop-app/pom.xml -Pintegration-tests verify
```

Test HTTP E2E w [scripts/e2e-smoke.sh](scripts/e2e-smoke.sh) sprawdza healthchecki banku i sklepu, rejestrację, logowanie, odświeżenie tokenu CSRF, koszyk, utworzenie zamówienia oraz idempotentną autoryzację płatności między sklepem a bankiem.

Pipeline GitHub Actions w [.github/workflows/ci.yml](.github/workflows/ci.yml) uruchamia walidację Mermaid, skan sekretów Gitleaks, skan zależności OSV, testy Control Center (Python/JS), testy jednostkowe i integracyjne obu aplikacji oraz pełny przepływ HTTP E2E.

---

## Konfiguracja sekretów i monitoring

- Nie dodawaj do repozytorium katalogu `.novabank/`, prawdziwych haseł baz danych, `BANK_API_KEY` / `BANK_API_KEYS`, kluczy Stripe, `TOTP_ENCRYPTION_KEY`, danych Vault AppRole, keystore'ów, kopii zapasowych ani logów.
- Opcjonalny monitoring Prometheus + Grafana + Alertmanager:
  ```bash
  bash scripts/monitoring/monitoring.sh setup
  bash scripts/monitoring/monitoring.sh start
  bash scripts/monitoring/monitoring.sh status
  ```
  Wymaga pliku `.novabank/monitoring/.env.monitoring` na bazie [infra/monitoring/.env.monitoring.example](infra/monitoring/.env.monitoring.example).

---

## Dokumentacja

Pełny podręcznik obsługi całej platformy — **NovaBank, NovaTech Shop i Control Center** — jest utrzymywany w dwóch równoważnych wersjach językowych:

- [General_Instruction.pl.md — polska](docs/General_Instruction.pl.md);
- [General_Instruction.md — angielska](docs/General_Instruction.md).

Są to jedyne dokumenty w `docs/`. Opisują pierwszy start, profile DEV/TEST/PROD, obsługę banku i sklepu, operacje Control Center, płatności/Stripe TEST, Vault/TOTP/TLS, monitoring, kopie/odtwarzanie/DR, testowanie i rozwiązywanie problemów. Opcjonalne wizualne wprowadzenie uruchomisz przez `bash scripts/control-center/interactive-guide.sh`.

---

## Licencja

Projekt jest udostępniany na licencji MIT. Szczegóły znajdują się w pliku [LICENSE](LICENSE).
