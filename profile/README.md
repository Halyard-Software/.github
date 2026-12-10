![Halyard Logo](logo_medium.png) 
# Halyard Software

We build **Kestrel**, an open-source, self-hosted helpdesk suite. 

## Kestrel
Free and completely open source. It has three tiers:

- **SDK** (`kestrel-sdk`): the plugin API.
- **Core** (`kestrel-core`): the Spring Boot host. It handles auth, tenancy,
  the event bus and plugin loading.
- **Apps**: everything else, ticketing included. Each app is a PF4J plugin
  shipped as one jar.

### Stack
![Java](https://img.shields.io/badge/java_21-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![PF4J](https://img.shields.io/badge/PF4J-1E4D8C?style=for-the-badge) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white) ![Liquibase](https://img.shields.io/badge/Liquibase-2962FF?style=for-the-badge&logo=liquibase&logoColor=white) ![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)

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
