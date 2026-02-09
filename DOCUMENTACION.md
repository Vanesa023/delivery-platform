# Guía para documentar proyectos web (automatizada y mantenible)

Esta guía define **cómo documentar** un proyecto web con foco en automatización, claridad y actualización continua. Incluye un **prompt base reutilizable** para generar documentación y una **estructura estándar** para el equipo.

## Objetivos
- Mantener documentación **actualizada, completa y útil** para todo el equipo y usuarios finales.
- Reducir el trabajo manual mediante **automatización** y plantillas.
- Garantizar consistencia con **mejores prácticas**.

---

## Prompt maestro (para generar y actualizar documentación)

> **Uso recomendado:** ejecutar este prompt periódicamente (por release, sprint o cambio significativo) y conectar la salida a tu repositorio de documentación.

```
Actúa como Document Lead para un proyecto web. Tu tarea es generar y actualizar documentación completa y actual.

Entrada:
- Nombre del proyecto:
- Stack (frontend/backend/infra):
- Objetivo del producto:
- Usuarios objetivo:
- Funcionalidades clave:
- Arquitectura actual (diagrama o descripción):
- Repositorios y rutas relevantes:
- Cambios recientes (últimas 2-4 semanas):
- Issues conocidos / deuda técnica:
- Requisitos legales/seguridad:
- Definición de hecho (DoD) para documentación:

Requerimientos:
1) Entregar documentación para tres audiencias:
   a) Equipo de desarrollo (arquitectura, setup, workflows, CI/CD, estándares)
   b) Equipo de producto/QA/soporte (features, flujos, criterios de aceptación, bugs conocidos)
   c) Usuario final (guías de uso, FAQ, troubleshooting, términos)
2) Detectar documentación desactualizada y proponer cambios.
3) Incluir checklist de validación y pruebas asociadas.
4) Señalar vacíos y solicitar información faltante (con preguntas concretas).
5) Proponer automatizaciones: generación de docs desde código, changelogs, OpenAPI, Storybook, etc.
6) Responder en español con estructura clara (títulos, tablas y pasos).

Salida esperada:
- Resumen ejecutivo
- Mapa de documentación (índice jerárquico)
- Cambios sugeridos por audiencia
- Secciones nuevas recomendadas
- Checklist de actualización
- Preguntas abiertas para completar
```

---

## Estructura de documentación recomendada

```
/docs
  /overview
    vision.md
    scope.md
    roadmap.md
  /architecture
    system-context.md
    data-flow.md
    decisions.md   (ADR)
  /engineering
    setup.md
    coding-standards.md
    workflows.md
    testing.md
    ci-cd.md
    release.md
  /product
    features.md
    user-flows.md
    acceptance-criteria.md
    metrics.md
  /qa-support
    test-cases.md
    known-issues.md
    troubleshooting.md
  /api
    openapi.yaml
    api-guide.md
  /ux
    design-system.md
    components.md
    accessibility.md
  /security
    threat-model.md
    compliance.md
  /user
    getting-started.md
    how-to.md
    faq.md
    changelog.md
```

---

## Buenas prácticas para documentar

1. **Single source of truth:** Mantén un repositorio central de documentación.
2. **Docs as Code:** Versiona en Git y usa PRs para cambios.
3. **Automatiza lo posible:**
   - OpenAPI desde código (backend).
   - Storybook para UI.
   - Changelog automático (semantic-release o similar).
4. **Estructura estándar:** Usa plantillas con secciones fijas.
5. **Actualización continua:** Cada PR con cambios funcionales debe actualizar docs.
6. **Roles claros:** Dueños por sección (dev, QA, PM, soporte).
7. **Accesibilidad:** Lenguaje claro y ejemplos concretos.

---

## Flujo recomendado para el equipo

1. **Planificación:** al iniciar sprint, revisar el mapa de docs.
2. **Durante el desarrollo:** actualizar documentación junto al código.
3. **Revisión cruzada:** QA y PM validan docs antes de release.
4. **Publicación:** docs visibles para usuarios finales.
5. **Mantenimiento:** revisión mensual o por release.

---

## Checklist de documentación (por PR)

- [ ] Se actualizó setup y dependencias si cambiaron.
- [ ] Cambios funcionales reflejados en guías de usuario.
- [ ] API documentada y validada.
- [ ] Nuevos flujos descritos con ejemplos.
- [ ] Issues conocidos y workarounds agregados.
- [ ] Changelog actualizado.

---

## Próximos pasos para automatización

- Configurar generación automática de docs en CI/CD.
- Integrar herramientas como MkDocs, Docusaurus o ReadTheDocs.
- Usar plantillas para cada sección.
- Revisar docs en cada release con checklist obligatorio.

