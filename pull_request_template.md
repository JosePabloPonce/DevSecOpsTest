## Resumen

Describe brevemente qué cambiaste y por qué.

## Cambios principales

-
-
-

## Decisiones y supuestos

-
-

## Validaciones ejecutadas

Marca únicamente las validaciones que realmente ejecutaste.

### Node.js

- [ ] `npm ci`
- [ ] `npm run lint`
- [ ] `npm test`
- [ ] `npm pack --dry-run`

### Docker

- [ ] La imagen se construyó correctamente.
- [ ] El contenedor inició correctamente.
- [ ] `GET /health` respondió con HTTP 200.
- [ ] Se ejecutó `docker image inspect`.

### Kubernetes y Helm

- [ ] `helm lint charts/devsecops-app`
- [ ] `helm template` generó correctamente los manifests.
- [ ] Deployment y Service utilizan el puerto 3000.
- [ ] Se configuraron probes y recursos.

### Azure Pipelines

- [ ] Los stages mantienen el orden solicitado.
- [ ] Se utiliza un template parametrizado.
- [ ] Se utiliza cache de npm y `npm ci`.
- [ ] El paquete `.tgz` se publica como artifact.
- [ ] Los manifests renderizados se publican como artifact.
- [ ] La imagen utiliza `Build.BuildId`.
- [ ] No se realiza push a un registry.

### Seguridad y documentación

- [ ] No se agregaron secretos.
- [ ] Gitleaks fue integrado o documentado.
- [ ] Se completaron `decisions.md` y `tooling-proposal.md`.
- [ ] No quedan `TODO` relacionados con la evaluación.

## Evidencias

```text
npm test:
npm run lint:
npm pack --dry-run:
docker build:
helm lint:
helm template:
gitleaks:
```

## Limitaciones conocidas

- Ninguna.
