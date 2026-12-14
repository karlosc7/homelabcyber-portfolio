# HomeLabCyber — Plan de trabajo inicial

## Enfoque

El hilo de trabajo se dedicará a seguridad ofensiva práctica en laboratorios autorizados, con atención especial a OT/ICS. El objetivo no es ejecutar herramientas a ciegas: se documentará qué hace cada paso, qué demuestra y qué no demuestra.

## Fases de trabajo

1. **Reconocimiento:** descubrir sistemas y superficie de ataque.
2. **Enumeración:** identificar servicios, versiones, protocolos y configuraciones.
3. **Explotación controlada:** validar debilidades reproducibles dentro del laboratorio.
4. **Análisis posterior:** estudiar privilegios, impacto y límites de la prueba.
5. **Detección:** analizar tráfico, eventos y alertas con herramientas disponibles.
6. **Mitigación:** proponer correcciones y validar su efecto.
7. **Informe:** conservar comandos, evidencias, resultados y conclusiones.

## Primer laboratorio elegido

OTForge, de acuerdo con la decisión tomada en el hilo. Repositorio: https://github.com/iburres/otforge

También quedan registrados como referencias futuras:
- https://github.com/Fortiphyd/GRFICSv3
- https://github.com/wren-creator/crosscreek

No se ha verificado todavía cuál es el propósito, la arquitectura ni el estado de mantenimiento de Crosscreek. Se revisará antes de asignarle una función dentro del plan.

## Entorno conocido

Windows 11, 16 GB de RAM y Docker instalado. Queda pendiente comprobar versiones de Docker, Git, Node.js y npm.

## Hitos

- [ ] Comprobar requisitos y versiones.
- [ ] Revisar README, licencia y método de instalación de OTForge.
- [ ] Desplegar el escenario y confirmar que funciona.
- [ ] Identificar la red aislada y la topología real.
- [ ] Iniciar Kali, si está disponible en el escenario.
- [ ] Realizar reconocimiento limitado al PLC simulado confirmado.
- [ ] Guardar resultados reales y capturas saneadas.
- [ ] Analizar Modbus y telemetría en prácticas posteriores.
- [ ] Redactar y revisar el informe antes de publicar.
