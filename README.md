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
| Dominio | `gonzalolab.local` |
| SIEM | Wazuh |

Por la RAM disponible, se prenden solo dos VMs a la vez: **DC + cliente** o **DC + Wazuh**, nunca las tres juntas.

## Avance por fases
| Fase | Qué incluye | Estado |
|---|---|---|
| 1. Infraestructura | VM del servidor, red interna aislada, IP fija, DNS | ✅ |
| 2. Dominio | Roles AD DS y DNS, bosque `gonzalolab.local` | ✅ |
| 3. Identidades | OUs, usuarios (script PowerShell + CSV) y grupos | ⏳ |
| 4. Equipos y políticas | Cliente unido al dominio y GPO (contraseñas/bloqueo, unidad de red, Panel de control) | ⏳ |
| 5. Mesa de ayuda | Reset y desbloqueo de cuentas, bajas, permisos (interfaz y PowerShell) | ⏳ |
| 6. Monitoreo con Wazuh | Agente en el DC, auditoría avanzada y detección de 4625, 4740, 4720 y 4728 con informe L1 | ⏳ |
| 7. Ticketing | Tickets de práctica con prioridad, SLA y escalamiento | ⏳ |

---

## Fase 1: Infraestructura (servidor DC01)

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

**Evidencia:** nombre DC01, IP 192.168.50.10 y DNS 127.0.0.1.

![ipconfig de DC01](evidencias/fase1-ipconfig.png)

**Problemas y solución**
- *Ctrl+Alt+Supr lo capturaba el equipo anfitrión:* en VirtualBox se usa Ctrl derecho + Supr.
- *La restauración de una instantánea falló (VBOX_E_INVALID_VM_STATE):* VirtualBox todavía estaba guardando otra instantánea; al reintentar funcionó.
- *"Red interna" no aparecía en la configuración:* estaba en modo Basic; en modo Expert aparece.
- *No se podía copiar y pegar en la VM:* lo resolví instalando las Guest Additions.
- *La hora de la VM no coincidía con la local:* ajusté la zona horaria (importa para correlacionar eventos en Wazuh).

Cierre de la fase: instantánea `dia1-dc01-ip-fija` con la VM apagada.

---

## Fase 2: Dominio `gonzalolab.local`

**Qué hice**
- Instalé los roles **AD DS** y **DNS** con sus herramientas de administración.
- Promoví DC01 a **controlador de dominio** creando un bosque nuevo, con DNS integrado:

```powershell
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Install-ADDSForest -DomainName "gonzalolab.local" -DomainNetbiosName "GONZALOLAB" -InstallDns `
  -SafeModeAdministratorPassword (Read-Host -AsSecureString "Contraseña DSRM")
```

- Verifiqué el resultado:

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode
Get-ADDomainController | Select-Object HostName, IPv4Address, IsGlobalCatalog
```

**Resultado**
| Dato | Valor |
|---|---|
| Dominio (DNS) | `gonzalolab.local` |
| Nombre NetBIOS | `GONZALOLAB` |
| Nivel funcional | Windows Server 2016 |
| Controlador de dominio | `DC01.gonzalolab.local` (192.168.50.10) |
| Catálogo global | Sí |

**Evidencia**

Dominio y controlador verificados por PowerShell:

![Get-ADDomain](evidencias/fase2-dominio-powershell.png)

![Get-ADDomainController](evidencias/fase2-controlador-powershell.png)

Roles AD DS y DNS en el Administrador del servidor:

![AD DS en el Administrador del servidor](evidencias/fase2-server-manager-adds.png)

![DNS en el Administrador del servidor](evidencias/fase2-server-manager-dns.png)

Consola "Usuarios y equipos de Active Directory" con el dominio:

![Usuarios y equipos de Active Directory](evidencias/fase2-usuarios-y-equipos.png)

**Conceptos clave**
- **Bosque / dominio:** el bosque es el límite de seguridad de AD; `gonzalolab.local` es su primer (y único) dominio.
- **Contraseña DSRM:** sirve para iniciar el DC en modo de restauración de servicios de directorio si AD se daña. Se guarda aparte de la del administrador.
- **Catálogo global:** copia parcial de todos los objetos del bosque; los equipos lo consultan para iniciar sesión y buscar objetos.

**Observaciones**
- Durante la promoción aparecen advertencias sobre delegación DNS y algoritmos criptográficos: son esperables en un dominio nuevo sin DNS padre.
- Después del primer reinicio, el Administrador del servidor muestra advertencias en los registros de Directory Service y DNS Server (por ejemplo, DNS 4013 mientras AD termina de iniciar). Revisarlas es un buen hábito: son los mismos registros que después va a leer Wazuh.

Cierre de la fase: instantánea `fase2-dominio-creado` con la VM apagada.
