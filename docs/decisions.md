# Decisions (máx. 1 página)

## Supuestos

- La aplicación Node.js escucha en el puerto `3000` y expone `GET /health`.
- El pipeline se ejecuta en un agente `ubuntu-latest`.
- No se requiere desplegar recursos reales ni publicar paquetes o imágenes en servicios externos.
- Docker y Helm están disponibles en el agente para las validaciones conceptuales.
- El repositorio contiene una sola aplicación Node.js y un único `package-lock.json`.

## Enfoque del pipeline

- Se mantuvieron los stages solicitados en este orden: `BuildAndTest → Package → Kubernetes → Container`.
- `BuildAndTest` instala dependencias con `npm ci`, usa cache de npm, ejecuta lint y pruebas.
- `Package` reutiliza el template de Node.js, genera el paquete con `npm pack` y lo mueve a `out/`.
- `Kubernetes` valida el chart con `helm lint` y genera manifests con `helm template`.
- `Container` construye la imagen con el tag `Build.BuildId`, genera evidencia con `docker image inspect` y no hace push.
- Gitleaks se integró como mejora opcional después de completar los requisitos obligatorios.

## Artefactos

- Se publica `out/` como Pipeline Artifact para conservar el archivo `.tgz` generado por `npm pack`.
- En una publicación real hacia Azure Artifacts se configuraría un feed npm, se autenticaría el proyecto con `npmAuthenticate@0` y se ejecutaría `npm publish` contra el registry interno.
- Como el paquete actual tiene `"private": true`, sería necesario retirarlo antes de una publicación real.
- Los manifests generados por `helm template` se publican como Pipeline Artifact para dejar evidencia del resultado renderizado.
- La salida de `docker image inspect` también se publica como evidencia de la imagen construida y del tag utilizado.

## Kubernetes / Helm

- Se corrigió la imagen para usar `devsecops-assessment-node`.
- Se alinearon Deployment, Service y contenedor al puerto `3000`.
- Se agregaron readiness y liveness probes sobre `/health`.
- Se definieron `requests` y `limits` básicos de CPU y memoria.
- Se corrigieron labels, selectors y `targetPort` para que el Service encuentre correctamente los pods.
- Se validó el chart con `helm lint` y se renderizó con `helm template`.

## Seguridad (opcional)

- Gitleaks se integró en el stage `BuildAndTest`.
- El escaneo revisa el historial completo del repositorio.
- Se genera un reporte JSON con los valores sensibles redactados.
- El reporte se publica como Pipeline Artifact incluso cuando existen hallazgos.
- La política configurada falla el pipeline cuando Gitleaks devuelve hallazgos.

## Riesgos / mejoras futuras

- Fijar explícitamente la versión de Helm y considerar fijar Gitleaks mediante digest de imagen.
- Integrar Trivy para escaneo de vulnerabilidades de la imagen.
- Publicar la imagen en un registry privado con firma y controles de acceso.
- Ajustar recursos y probes con métricas reales.
- Agregar cobertura de pruebas y quality gates.
- Utilizar valores y namespaces específicos por ambiente.
