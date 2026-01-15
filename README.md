# home-server

## Descripción

Proyecto de **Home Server**.

El objetivo es crear entorno virtualizado y utilizarlo como base de home server, incluyendo:

* Docker
* CI/CD
* Seguridad
* Backups
* Infraestructura reproducible

El proyecto comienza en un entorno local y luego migra a hardware real.

## Objetivos del proyecto

* Diseñar un home server productivo
* Automatizar el deploy de aplicaciones
* Operar servicios con buenas prácticas
* Integrar una aplicación real (Java + Spring Boot)
* Documentar decisiones técnicas

---

## Stack (evolutivo)

* Linux (Ubuntu Server LTS)
* Docker / Docker Compose
* GitHub Actions (CI/CD)
* Reverse Proxy (Traefik / Nginx)
* Monitoring (Prometheus, Grafana)
* Java + Spring Boot
* AWS (no es seguro)

---

## Estructura del repositorio

```
.
├── apps/                  # Aplicaciones deployadas en el server
│   
│
├── docker/                # Dockerfiles e imágenes custom
│   ├── traefik/
│   └── monitoring/
│
├── compose/               # Docker Compose por stack
│   ├── base/
│   ├── monitoring/
│   └── apps/
│
├── infra/                 # Infraestructura como código
│   ├── terraform/
│   └── ansible/
│
├── ci/                    # Pipelines CI/CD
│   └── github-actions/
│
├── docs/                  # Documentación técnica
│   ├── architecture.md
│   ├── decisions.md
│   └── incidents.md
│
├── scripts/               # Scripts de automatización
│
├── .env.example           # Variables de entorno de ejemplo
├── README.md
└── roadmap.md
```

## Roadmap

* [ ] Server local en VM
* [ ] Docker base
* [ ] App Spring Boot dockerizada
* [ ] CI/CD
* [ ] Reverse proxy
* [ ] Monitoring
* [ ] Backups
* [ ] Migración a hardware real


## Finalidad

> Todo servicio debe ser:
>
> * reproducible
> * automatizado
> * observable
> * documentado


## Estado

En proceso
