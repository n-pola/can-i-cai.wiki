## Server
* Hetzner CX22
* Gehosted in Nürnberg -> DSGVO
* Gute Erfahrung mit Provider
* Adäquater Preis
* Einzelner Server, da kein großartig Verteiltes System vorliegt und dieser für das hosten der benötigten Komponenten ausreichend ist

## Server setup
* Alle services (backend, frontend, parser, db, rev-proxy) in einer docker-compose definiert
* Nur der rev-proxy ist expose auf port 80 und 443
* rev-proxy verteilt Anfragen an frontend und backend
* rev-proxy ist verantwortlich für SSL termination, compression und cache headers
* Parser läuft einmalig bei jedem Deployment

## Deployment
* Github workflow, welcher bei release läuft
* Builded alle services in prod form als docker image
* Images werden in GitHub registry gespeichert
* Parser image enthält markdown daten
* Workflow meldet sich per ssh auf dem server an und pulled neue images
* Workflow überträgt benötigte configs für deploymen (nginx config, docker-compose file)
* Workflow triggerd restart aller komponenten via ssh