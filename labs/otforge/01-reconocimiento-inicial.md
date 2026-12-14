# OTForge — Misión 01: preparación y reconocimiento inicial

<figure>
  <img src="../../assets/homelabcyber-cover.png" alt="Ilustración conceptual de ciberseguridad industrial" width="100%">
  <figcaption>Ilustración conceptual del portfolio; no representa una captura del simulador ni su topología real.</figcaption>
</figure>

- **Estado:** planificada; no ejecutada ni verificada.
- **Sistema anfitrión:** Windows 11.
- **RAM:** 16 GB.
- **Docker:** instalado; versión pendiente.
- **Repositorio:** https://github.com/iburres/otforge

## 1. Objetivo

Preparar el laboratorio OTForge y aprender a identificar la red del escenario. Después, realizar un reconocimiento TCP muy limitado contra el PLC simulado, una vez confirmada su dirección IP en la topología desplegada.

## 2. Alcance y autorización

El único objetivo permitido para esta práctica es el PLC que forme parte del laboratorio local y aislado. No escanear redes domésticas, corporativas, públicas ni direcciones tomadas de ejemplos sin confirmarlas en el escenario real.

## 3. Preparación en Windows 11

Abrir PowerShell y registrar las versiones:

```powershell
docker --version
docker compose version
git --version
node --version
npm --version
```

En el hilo se propuso Node.js 22 o superior como requisito de preparación. Confirmar siempre la versión requerida en la documentación vigente de OTForge antes de instalar o actualizar.

Clonado propuesto:

```powershell
cd $HOME
git clone https://github.com/iburres/otforge.git
cd otforge
```

Antes de iniciar la aplicación, leer el README del repositorio y seguir las instrucciones actuales de instalación. En el hilo se mencionó `npm run dev` como posible comando de arranque, pero debe comprobarse en la versión descargada; no se considera validado en este informe.

## 4. Aislamiento

- Confirmar qué redes Docker crea el proyecto.
- Revisar qué puertos publica y en qué interfaces.
- No exponer los servicios del laboratorio a Internet.
- Mantener el escenario aislado y aplicar las recomendaciones de seguridad de sus mantenedores.

En una conversación previa se propuso una regla de firewall para varios puertos. No se incluye como instrucción de ejecución aquí porque los puertos y el comportamiento de red deben verificarse primero contra la versión instalada y la configuración local. No aplicar reglas genéricas sin entender su alcance.

## 5. Reconocimiento desde Kali

Una vez que Kali esté iniciada dentro del laboratorio, ejecutar:

```bash
ip addr
ip route
```

Registrar la interfaz que conecta con la red OT y la ruta de la subred del laboratorio. No publicar direcciones de interfaces que pertenezcan a redes reales.

## 6. Identificar el objetivo

En el hilo se mencionó `10.200.10.10` como dirección de ejemplo para un OpenPLC y TCP/502 como puerto habitual de Modbus TCP. **No se ha verificado que esa IP corresponda al escenario que se vaya a desplegar.** Confirmar la IP del PLC en la topología real antes de continuar.

Solo después de confirmar que la dirección pertenece al PLC simulado, se podrá ejecutar:

```bash
nmap -Pn -sT -sV -p 502 -oN plc-recon.txt <IP_PLC_LAB>
```

Sustituir `<IP_PLC_LAB>` por la dirección confirmada. El escaneo se limita a TCP/502 del PLC local autorizado.

### Significado de las opciones

- `-Pn`: omite el descubrimiento de host basado en ping.
- `-sT`: utiliza el establecimiento de conexión TCP.
- `-sV`: intenta identificar el servicio.
- `-p 502`: limita el escaneo al puerto TCP 502.
- `-oN`: guarda la salida en formato normal.

Un puerto abierto no demuestra por sí solo que el PLC sea vulnerable ni que el protocolo esté configurado de forma insegura.

## 7. Resultados

**Pendiente de ejecución.** No se ha recibido salida de `ip addr`, `ip route` ni Nmap. No se afirma que el PLC esté accesible ni que TCP/502 esté abierto.

Completar después de la práctica:
- Interfaz Kali:
- Subred OT confirmada:
- IP del PLC confirmada:
- Resultado TCP/502:
- Servicio identificado por Nmap:
- Fecha y versiones:
- Observaciones:

## 8. Evidencias que se añadirán

- `evidence/otforge/01-topologia-real.png`
- `evidence/otforge/02-kali-ip-addr.txt`
- `evidence/otforge/03-kali-ip-route.txt`
- `evidence/otforge/04-nmap-plc.txt`

Añadir únicamente evidencias obtenidas realmente. Ocultar datos del anfitrión, credenciales, tokens, rutas privadas y cualquier dato ajeno.

## 9. Preguntas de análisis

1. ¿Qué interfaz conecta Kali con la red OT?
2. ¿Cuál es la subred real del laboratorio?
3. ¿La IP objetivo pertenece al PLC simulado?
4. ¿Responde el PLC a conexiones TCP?
5. ¿Está abierto TCP/502?
6. ¿Qué servicio identifica Nmap?
7. ¿Qué conclusiones no pueden extraerse de este escaneo?
8. ¿Qué controles podrían restringir el acceso al servicio?

## 10. Siguiente paso

Una vez documentado el reconocimiento, la siguiente práctica será analizar el protocolo Modbus TCP de forma controlada y observar el tráfico con herramientas de análisis. Cualquier lectura o escritura de variables deberá diseñarse para el simulador, con alcance confirmado y sin afectar sistemas externos.
