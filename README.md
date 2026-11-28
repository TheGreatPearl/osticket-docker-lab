# osTicket Helpdesk Docker Lab

A local, containerized **osTicket** Helpdesk and IT service management lab built with Docker Compose (`devinsolutions/osticket:latest` and `mariadb:10.11`), configured with Hebrew localization, `Asia/Jerusalem` timezone, custom SLA policies, automated Help Topic routing, and full ticket lifecycle workflows.

## Architecture & Stack

* **Helpdesk Application:** `devinsolutions/osticket:latest` exposed on port `8080`
* **Database:** `mariadb:10.11` with persistent storage via the `osticket_db_data` Docker volume
* **Localization & Time:** Hebrew interface support with `Asia/Jerusalem` (`IST`) time zone for accurate SLA and `Due Date` calculations

## Quick Start

1. Clone the repository and review `docker-compose.yml`:
   `git clone https://github.com/TheGreatPearl/osticket-docker-lab.git`
   `cd osticket-docker-lab`
2. Replace the placeholder credentials (`!ChangeMe123` / `ChangeMeSecret123`) in `docker-compose.yml` before starting the stack.
3. Start the containers:
   `docker compose up -d`
4. Access the application:
   * **End-User Portal:** `http://127.0.0.1:8080/`
   * **Agent & Admin Panel:** `http://127.0.0.1:8080/scp`
5. Stop the containers without deleting persisted data:
   `docker compose stop`

## Configured Workflows & Lab Scenarios

* **SLA Plans:** Configured `Default SLA` and a custom `Urgent - 4h` plan (`Grace Period: 4` hours) with `Transient` enabled so SLA targets can adapt when tickets change help topics or departments.
* **Help Topic Automation:** Linked `Urgent - 4h` to the `Report a Problem` help topic so new tickets submitted through the user portal automatically calculate a 4-hour `Due Date`.
* **Ticket Lifecycle Management:** Practiced claiming/assigning tickets to an agent, posting internal notes (with required note validation), replying to users, and transitioning tickets to `Closed`.

## Security & Lab Notes

* The `docker-compose.yml` file in this repository uses sanitized placeholder values (`!ChangeMe123`) instead of real credentials.
* Persistent database volumes (`osticket_db_data`) are preserved across `docker compose stop` / `start` cycles. Avoid `docker compose down -v` unless you intend to wipe the database volume.

## Next Steps

* Build out organizational **Departments** (e.g., Tier 1 Helpdesk, Infrastructure) and **Agents** with scoped permissions.
* Add **Canned Responses** and **Knowledgebase** articles, plus architecture/UI screenshots.
