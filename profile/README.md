 ![Halyard Logo](logo_medium.png) 
# Halyard Software

We build **Kestrel**, an open-source, self-hosted helpdesk suite. 

## Kestrel
Free and completly open source. It has three tiers:

- **SDK** (`kestrel-sdk`): the plugin API.
- **Core** (`kestrel-core`): the Spring Boot host. It handles auth, tenancy,
  the event bus and plugin loading.
- **Apps**: everything else, ticketing included. Each app is a PF4J plugin
  shipped as one jar.

**Stack:** Java 21, Spring Boot 4.1, PF4J, MongoDB, Redis, Nginx, Docker, Liquibase.

## Status
Early design and spike phase. The first milestones are:
- [ ] Core skeleton
- [ ] App loading
- [ ] Tenancy and auth
- [ ] `app-ticketing` and `app-reporting`

## Get involved
Issues and discussions are welcome once the first repo is public.

## Support
Support and long-term-support (LTS) plans are available for private versions.

## Licence
GNU Affero General Public License (AGPL)
