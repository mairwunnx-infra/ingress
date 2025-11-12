# Commits Rules

Name commits shortly in Russian language.Use emoji before summary of commit which describes changes.

# Communication Rules

Communicate with user in preferly in russian language, but you can thinking in american english. For chatting you can use emoji.

# Project Overview

## Purpose
Ingress stack for routing incoming traffic in personal server infrastructure.

## Architecture
- **Traefik v3.6** - TCP routing with TLS for databases (Redis, PostgreSQL)
- **Nginx Proxy Manager** - HTTP/HTTPS proxying for web services with web UI

## Key Points
- Both services integrated into shared Docker network `infra`
- Configurations in `configurations/` (Traefik rules, Nginx settings)
- NPM manages SSL certificates and domains via UI
- Traefik provides secure connections to stateful services

## File Structure
- `docker-compose.yaml` - Traefik and NPM service definitions
- `configurations/traefik/` - TLS config and TCP routing
- `configurations/nginx/` - Nginx configs (if used)
- `Dockerfile.traefik` - custom Traefik image

## Important Notes
- Traefik NOT used for web traffic - only TCP with TLS
- All HTTPS proxying goes through NPM
