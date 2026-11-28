# osTicket Helpdesk Docker Lab

A local, containerized **osTicket** Helpdesk and IT service management lab built with Docker Compose (`devinsolutions/osticket:latest` and `mariadb:10.11`), configured with Hebrew localization, `Asia/Jerusalem` timezone, custom SLA policies, automated Help Topic routing, and full ticket lifecycle workflows.

## Architecture & Stack

* **Helpdesk Application:** `devinsolutions/osticket:latest` exposed on port `8080`
* **Database:** `mariadb:10.11` with persistent storage via the `osticket_db_data` Docker volume
* **Localization & Time:** Hebrew interface support with `Asia/Jerusalem` (`IST`) time zone for accurate SLA and `Due Date` calculations

## Quick Start

1. Clone the repository and review `docker-compose.yml`:
   ```bash
   git clone [https://github.com/TheGreatPearl/osticket-docker-lab.git](https://github.com/TheGreatPearl/osticket-docker-lab.git)
   cd osticket-docker-lab
