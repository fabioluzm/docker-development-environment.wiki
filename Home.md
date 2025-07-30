Welcome to the docker-development-environment wiki!

# Docker Development Environment

### This repository contains docker-based infrastructures:

- PostgreSQL database environment
- MySQL database environment
- Wordpress project on isolated environment

## Folder Structure

```
repository
  ├── postgres/
  │    ├── docker-compose-postgres.yml
  ├── mysql/
  │    ├── docker-compose-mysql.yml
  ├── wordpress-project/
  │    ├── .env.example
  │    ├── docker-compose-db-init.yml
  │    ├── docker-compose-wordpress.yml
  │    ├── docker-compose-override.yml
  │    ├── dump.sql (for test purposes)
  │    ├── Makefile
  │    └── wp-config.php
  └── README.md
```