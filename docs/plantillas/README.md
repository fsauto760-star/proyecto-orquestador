# Plantillas

Documentos operativos reutilizables. Las plantillas de Issue y Pull Request viven en `.github/` porque
GitHub las carga automáticamente; aquí se documentan las que no tienen integración nativa.

| Plantilla | Ubicación | Uso |
| --- | --- | --- |
| Feature con contrato | [`../../.github/ISSUE_TEMPLATE/feature-contrato.md`](../../.github/ISSUE_TEMPLATE/feature-contrato.md) | Todo requerimiento nuevo del MVP |
| Bug de QA | [`../../.github/ISSUE_TEMPLATE/bug-qa.md`](../../.github/ISSUE_TEMPLATE/bug-qa.md) | Fallo detectado en revisión o uso |
| Señal tecnológica | [`../../.github/ISSUE_TEMPLATE/senal-tecnologica.md`](../../.github/ISSUE_TEMPLATE/senal-tecnologica.md) | Entrada del bucle de retroalimentación |
| Pull Request | [`../../.github/pull_request_template.md`](../../.github/pull_request_template.md) | Apertura de PR |
| Daily check-in | [`daily-checkin.md`](daily-checkin.md) | Reporte asíncrono diario |
| Acta de cierre de hito | [`acta-cierre-hito.md`](acta-cierre-hito.md) | Cierre de etapa o release |
| Ficha tecnológica | [`ficha-tecnologia.md`](ficha-tecnologia.md) | Evaluación de una tecnología antes de adoptarla |

## Regla

Una plantilla no se copia y se modifica en local: se usa la del repositorio. Si una plantilla ya no sirve,
se cambia aquí con un PR `docs:` y se avisa en el daily.
