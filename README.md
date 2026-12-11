# Laboratorio Active Directory + Wazuh (Home Lab)

Laboratorio personal para practicar tareas de **Soporte IT / Mesa de ayuda** y de **Analista SOC L1** sobre un dominio de Active Directory monitoreado con Wazuh.

> Es un laboratorio de práctica en máquinas virtuales, no un entorno productivo.

## Objetivo
- Armar un dominio Windows desde cero (controlador de dominio, usuarios, grupos, GPO y un cliente unido).
- Resolver tareas típicas de mesa de ayuda por interfaz y por PowerShell.
- Conectar el controlador de dominio a Wazuh y detectar eventos de seguridad (4625, 4740, 4720, 4728) con un informe tipo L1 por caso.

## Entorno
| Componente | Detalle |
|---|---|
| Host | PC con Windows, 8 GB de RAM, VirtualBox 7.2 |
| DC01 | Windows Server 2022 (evaluación), 2 GB RAM, 2 CPU, IP 192.168.50.10 |
| Red | Red interna de VirtualBox `labnet` (aislada) |
| Dominio | `gonzalolab.local` (día 2) |
| SIEM | Wazuh (semana 2) |

Por la RAM disponible, el lab se usa en fases: **DC + cliente** o **DC + Wazuh**, nunca las tres VMs juntas.

## Avance
| Día | Tarea | Estado |
|---|---|---|
| 1 | Servidor DC01: red interna, IP fija, DNS | ✅ |
| 2 | Roles AD DS y DNS, bosque `gonzalolab.local` | ⏳ |
| 3 | OUs, usuarios (script PowerShell + CSV) y grupos | ⏳ |
| 4 | Cliente Windows unido al dominio | ⏳ |
| 5 | GPO: contraseñas/bloqueo, unidad de red, Panel de control | ⏳ |
| 6 | Tareas de mesa de ayuda (reset, desbloqueo, bajas, permisos) | ⏳ |

---

## Día 1: servidor DC01

**Qué hice**
- Preparé una VM con Windows Server 2022 (con escritorio): 2 GB de RAM, 2 CPU y disco dinámico de 50 GB.
- La conecté a una **red interna** (`labnet`), aislada de la red de mi casa.
- Instalé las Guest Additions para tener portapapeles compartido.
- Configuré nombre, IP fija y DNS por PowerShell:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.50.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
Rename-Computer -NewName DC01 -Restart
Set-TimeZone -Id "Argentina Standard Time"
```

**Por qué el DNS apunta a 127.0.0.1:** el controlador de dominio también va a ser el servidor DNS del dominio. Active Directory depende del DNS para que los equipos encuentren al controlador, así que el servidor se consulta a sí mismo.

**Evidencia:** `evidencias/dia1-ipconfig.png` (nombre DC01, IP 192.168.50.10, DNS 127.0.0.1).

**Problemas y solución**
- *Ctrl+Alt+Supr lo capturaba el equipo anfitrión:* en VirtualBox se usa Ctrl derecho + Supr.
- *La restauración de una instantánea falló (VBOX_E_INVALID_VM_STATE):* VirtualBox todavía estaba guardando otra instantánea; al reintentar funcionó.
- *"Red interna" no aparecía en la configuración:* estaba en modo Basic; en modo Expert aparece.
- *No se podía copiar y pegar en la VM:* lo resolví instalando las Guest Additions.
- *La hora de la VM no coincidía con la local:* ajusté la zona horaria (importa para correlacionar eventos en Wazuh).

Cierre del día: instantánea `dia1-dc01-ip-fija` con la VM apagada.
