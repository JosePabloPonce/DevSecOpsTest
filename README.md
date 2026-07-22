# DevSecOps Assessment (Node + Azure Pipelines + Helm)

Este repositorio contiene la solución de la prueba técnica de Ingeniero DevSecOps.

## Ejecutar local
```bash
npm ci
npm test
npm start
```

## Health endpoint
- GET http://localhost:3000/health

## Pipeline

El YAML principal está en `ado/azure-pipelines.yml` y mantiene los stages `BuildAndTest`, `Package`, `Kubernetes` y `Container`.

## Artefactos

La salida de `npm pack` se genera en `out/` y se publica como Pipeline Artifact.

## Kubernetes / Helm

El chart está en `charts/devsecops-app/` y configura la aplicación Node.js en el puerto `3000`, con probes y recursos.
