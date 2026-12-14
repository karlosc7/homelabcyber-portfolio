# OTForge — Preparación y reconocimiento inicial

**Estado: preparación; resultados todavía no verificados.**

Repositorio: https://github.com/iburres/otforge

## Entorno del operador
- Sistema anfitrión: Windows 11
- RAM: 16 GB
- Docker: instalado (versión pendiente)
- Git: pendiente de comprobar
- Node.js: pendiente de comprobar

## Comprobaciones
En PowerShell:

```powershell
docker --version
docker compose version
git --version
node --version
npm --version
```

## Obtener el proyecto
Sigue primero las instrucciones vigentes del repositorio oficial:

```powershell
git clone https://github.com/iburres/otforge.git
cd otforge
```

Revisa README, requisitos y método de instalación de la versión descargada antes de ejecutarla.

## Práctica 01 — Reconocimiento del PLC
**Estado: pendiente de ejecución.**

Alcance: únicamente la IP del PLC del escenario, después de confirmarla en la topología real. No asumas direcciones de ejemplos anteriores.

En Kali:

```bash
ip addr
ip route
```

Una vez confirmada la IP del PLC simulado, escaneo limitado al servicio Modbus del activo autorizado:

```bash
nmap -Pn -sT -sV -p 502 -oN plc-recon.txt <IP_PLC_LAB>
```

Sustituye el marcador por la dirección confirmada. No ejecutes el escaneo contra redes externas.

## Resultados
Pendiente. Añade la salida real después de ejecutar la práctica.

## Evidencias previstas
- `evidence/otforge/01-lab-topology.png`
- `evidence/otforge/02-kali-network-config.png`
- `evidence/otforge/03-nmap-result.png`
- `evidence/otforge/plc-recon.txt`

## Preguntas de análisis
1. ¿Qué interfaz conecta Kali con la red OT?
2. ¿Cuál es la subred del laboratorio?
3. ¿Responde el PLC a conexiones TCP?
4. ¿Está accesible TCP/502?
5. ¿Qué identifica Nmap y qué no demuestra?
6. ¿Qué controles limitarían el acceso?

## Fuente
https://github.com/iburres/otforge
