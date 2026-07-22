# Propuesta de herramienta

## Paso del flujo a mejorar

Escaneo de vulnerabilidades en las dependencias y en la imagen Docker antes de considerar su publicación o despliegue.

## Herramienta propuesta

- **Nombre:** Trivy
- **Tipo:** Open Source
- **Función:** Detectar vulnerabilidades conocidas en dependencias, archivos del repositorio e imágenes de contenedor.

## Integración en el pipeline

La herramienta se integraría en el stage `Container`, después de construir la imagen y antes de una posible publicación hacia un registry.

Ejemplo conceptual:

```bash
trivy image \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  devsecops-assessment-node:$(Build.BuildId)
```

El reporte también podría generarse en formato JSON y publicarse como Pipeline Artifact:

```bash
trivy image \
  --format json \
  --output trivy-report.json \
  devsecops-assessment-node:$(Build.BuildId)
```

## Justificación

Trivy permite detectar vulnerabilidades conocidas antes de que una imagen llegue a un ambiente de ejecución.

Su integración es apropiada porque:

- Puede ejecutarse sin desplegar la aplicación.
- Analiza las dependencias incluidas en la imagen final.
- Permite filtrar hallazgos por severidad.
- Puede generar reportes que se conservan como evidencia del pipeline.
- Es sencillo de integrar en un flujo de CI/CD.

## Criterios de éxito

La integración se consideraría exitosa cuando:

- El análisis se ejecute en cada construcción de la imagen.
- Se genere un reporte como evidencia.
- El pipeline falle ante vulnerabilidades `CRITICAL`.
- Las vulnerabilidades `HIGH` sean revisadas y corregidas o justificadas.
- Las excepciones tengan responsable y fecha de vencimiento.

## Riesgos y limitaciones

- Puede producir falsos positivos o hallazgos sin una corrección disponible.
- La base de vulnerabilidades debe mantenerse actualizada.
- Un fallo automático por todos los hallazgos podría bloquear entregas innecesariamente.
- El análisis incrementa el tiempo de ejecución del pipeline.
- El resultado depende de que la imagen final contenga versiones identificables de sus dependencias.

La política de fallo debe aplicarse inicialmente a vulnerabilidades críticas y ajustarse según el riesgo y las políticas de la organización.

## Alternativa B

Como alternativa se podría utilizar **Grype** para analizar vulnerabilidades en imágenes y sistemas de archivos.

Grype ofrece una integración similar y también puede combinarse con **Syft** para generar un SBOM de los componentes incluidos en la imagen.
