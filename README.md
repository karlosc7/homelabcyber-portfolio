# HomeLabCyber — Portfolio de Ciberseguridad

![HomeLabCyber — ilustración conceptual](assets/homelabcyber-cover.png)

**Portfolio práctico de aprendizaje en ciberseguridad**, con orientación a seguridad ofensiva controlada, redes y entornos OT/ICS.

> **Estado del proyecto:** fase de preparación. Este repositorio reúne el plan, los laboratorios de referencia y la primera práctica diseñada. Los resultados técnicos se añadirán cuando se ejecuten y verifiquen; no se presentan resultados ficticios.

## Objetivo

Desarrollar y documentar competencias para identificar, analizar y evaluar debilidades en sistemas propios, simuladores y entornos con autorización expresa. Cada práctica combina metodología ofensiva, evidencias reproducibles y análisis de mitigación.

## Líneas de trabajo

1. Reconocimiento: identificar activos y superficie de exposición.
2. Enumeración: estudiar servicios, versiones, protocolos y configuraciones.
3. Explotación controlada: validar vulnerabilidades dentro del alcance autorizado.
4. Análisis posterior: comprender el impacto y los límites de lo demostrado.
5. Detección: revisar telemetría, tráfico y alertas.
6. Mitigación: proponer y comprobar controles correctivos.
7. Documentación: producir informes técnicos claros y reproducibles.

## Laboratorios de referencia

Los tres enlaces siguientes proceden de los archivos aportados al proyecto:

| Laboratorio | Repositorio | Estado en este portfolio |
|---|---|---|
| GRFICSv3 | [Fortiphyd/GRFICSv3](https://github.com/Fortiphyd/GRFICSv3) | Pendiente de revisar y desplegar |
| Crosscreek | [wren-creator/crosscreek](https://github.com/wren-creator/crosscreek) | Pendiente de revisar propósito, documentación y licencia |
| OTForge | [iburres/otforge](https://github.com/iburres/otforge) | Primer laboratorio seleccionado; preparación pendiente de validar |

Los enlaces no implican que los proyectos estén instalados, ejecutados o auditados. Antes de utilizarlos, revisar su documentación, requisitos, licencia, versiones y arquitectura actuales.

## Entorno de trabajo registrado

- Sistema anfitrión: Windows 11.
- Memoria RAM: 16 GB.
- Docker: instalado (versión exacta pendiente de registrar).
- Git y Node.js: pendientes de comprobar.
- Máquina de análisis prevista: Kali Linux dentro del laboratorio, si el escenario lo permite.

## Primera misión

[OTForge — Misión 01: preparación y reconocimiento inicial](labs/otforge/01-reconocimiento-inicial.md)

Estado: **planificada, no ejecutada**. Las IP de ejemplo citadas en las notas de preparación deben confirmarse en la topología real antes de utilizarlas.

## Estructura del repositorio

- `assets/`: imágenes e ilustraciones del portfolio.
- `docs/`: metodología y plan de trabajo.
- `labs/`: fichas e informes de laboratorios.
- `templates/`: plantillas de informes.
- `evidence/`: capturas y resultados reales, saneados.
- `scripts/`: scripts propios y documentados.
- `notes/`: apuntes técnicos.

## Cómo documentar una práctica

Cada informe debe registrar: objetivo, autorización y alcance, arquitectura, versiones de herramientas, metodología, comandos, resultados observados, evidencias, análisis, limitaciones, mitigaciones y conclusiones. Distinguir siempre entre hecho confirmado, hipótesis y tarea pendiente.

## Uso responsable y publicación

- Realizar pruebas activas únicamente sobre sistemas propios, simuladores o activos con autorización explícita.
- Mantener el laboratorio aislado de redes domésticas, corporativas y públicas.
- No publicar credenciales, tokens, claves privadas, datos personales, IP públicas sensibles ni PCAP sin revisar.
- No subir archivos de terceros del laboratorio salvo que su licencia permita redistribuirlos.
- Revisar capturas y logs para eliminar información del equipo anfitrión.
- Mantener privado el repositorio mientras se revisan las evidencias; publicar solo contenido saneado.

## Imagen de portada

`assets/homelabcyber-cover.png` es una **ilustración conceptual generada para este portfolio**. No es una captura real de OTForge, GRFICSv3 ni de una red desplegada.
