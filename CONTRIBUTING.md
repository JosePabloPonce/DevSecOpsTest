# Contribución

## Flujo de trabajo

1. Haz un fork y clona el repositorio:

```bash
git clone https://github.com/JosePabloPonce/DevSecOpsTest.git
cd DevSecOpsTest
```

2. Crea la rama solicitada:

```bash
git checkout -b feature/assessment
```

3. Instala las dependencias desde el lockfile:

```bash
npm ci
```

4. Realiza cambios enfocados y crea commits descriptivos.
5. Ejecuta las validaciones locales.
6. Abre un Pull Request hacia `main`.

## Validaciones locales

Ejecuta desde Git Bash:

```bash
npm ci
npm run lint
npm test
npm pack --dry-run
```

Para validar Docker:

```bash
docker build -t devsecops-assessment-node:local .

docker run --rm -d \
  --name devsecops-assessment \
  -p 3000:3000 \
  devsecops-assessment-node:local

curl --fail http://localhost:3000/health
docker stop devsecops-assessment
```

Para validar Helm:

```bash
helm lint charts/devsecops-app

helm template devsecops-app charts/devsecops-app \
  --namespace default \
  --set-string image.tag=local
```

## Convención de commits

Usa mensajes breves y descriptivos:

```text
chore(repo): mejorar archivos de contribución
build(node): agregar instalación reproducible
ci: completar pipeline de Azure DevOps
fix(helm): corregir puertos y probes
fix(container): mejorar Dockerfile
docs: completar documentación técnica
```

## Seguridad

- No agregues credenciales, tokens ni claves privadas.
- No almacenes secretos directamente en el pipeline.
- No subas archivos `.env` con datos reales.
- No publiques imágenes ni paquetes en servicios externos.
- Revisa los hallazgos antes de agregar exclusiones.

## Pull Request

El Pull Request debe:

- Explicar qué se modificó y por qué.
- Indicar las validaciones realmente ejecutadas.
- Documentar supuestos o limitaciones.
- Mantener consistencia entre Node.js, Docker, Helm y el pipeline.
- No incluir secretos ni archivos generados.
- No dejar `TODO` relacionados con la evaluación.
