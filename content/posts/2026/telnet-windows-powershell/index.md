---
title: "Telnet en Windows: cómo probar puertos TCP y reemplazarlo con PowerShell"
date: 2026-11-28T08:35:00-05:00
draft: false
description: "Aprende qué es Telnet, cómo interpretar su pantalla negra y cómo diagnosticar conectividad TCP, DNS y servicios de red con PowerShell."
categories:
  - Windows
  - PowerShell
tags:
  - Redes
  - Telnet
  - Troubleshooting
---

Telnet es una herramienta clásica de administración de redes que todavía
aparece en muchos procedimientos de diagnóstico. Aunque ya no es
recomendable para administrar servidores de forma remota, puede
utilizarse para comprobar si un equipo acepta conexiones TCP en un
puerto determinado.

En Windows podemos realizar esa misma comprobación con PowerShell y
obtener resultados más claros, además de automatizar las pruebas y
ampliar el diagnóstico.

En esta guía veremos qué es Telnet, cómo habilitar el cliente en
Windows, cómo interpretar su conocida pantalla negra y qué comandos de
PowerShell podemos utilizar como alternativa.

## ¿Qué es Telnet?

Telnet es un protocolo de comunicación que permite establecer una sesión
de texto entre un cliente y un servicio remoto. Funciona sobre TCP y
utiliza el puerto **23** de forma predeterminada.

Históricamente se utilizó para acceder a sistemas y dispositivos de red
mediante una terminal. Sin embargo, Telnet no cifra la comunicación: los
datos intercambiados, incluidas las credenciales, pueden viajar en texto
plano.

Por esta razón, no debe utilizarse para administrar sistemas a través de
redes no confiables. Para administración remota segura se utilizan
alternativas como SSH. En entornos Windows también contamos con
PowerShell Remoting.

### Telnet como herramienta de diagnóstico

Además de su uso como terminal remota, el cliente Telnet se ha utilizado
para comprobar si un puerto TCP acepta conexiones.

Por ejemplo:

```cmd
telnet 172.27.219.169 3389
```

Este comando intenta establecer una conexión TCP con el puerto 3389 del
equipo `172.27.219.169`.

Es importante entender qué demuestra esta prueba: permite saber si se
pudo establecer una conexión TCP. **No confirma por sí sola que la
aplicación o el servicio esté funcionando correctamente.**

## Habilitar el cliente Telnet en Windows

El cliente Telnet es una característica opcional de Windows y puede no
estar instalado de forma predeterminada.

### Desde la interfaz gráfica

1.  Abre el Panel de control.
2.  Ingresa en **Programas**.
3.  Selecciona **Activar o desactivar las características de Windows**.
4.  Busca y marca **Cliente Telnet**.
5.  Confirma la instalación.

### Desde CMD

Abre una consola con permisos de administrador y ejecuta:

```cmd
dism /online /Enable-Feature /FeatureName:TelnetClient
```

### Desde PowerShell

También puedes habilitarlo con:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName TelnetClient
```

Para consultar el estado de la característica:

```powershell
Get-WindowsOptionalFeature -Online -FeatureName TelnetClient
```

## Cómo utilizar Telnet para probar un puerto

La sintaxis general es:

```cmd
telnet servidor puerto
```

Algunos ejemplos:

```cmd
telnet 192.168.1.10 3389
telnet servidor.dominio.local 445
telnet mail.dominio.com 25
telnet google.com 443
```

Estos ejemplos intentan establecer conexiones TCP con los puertos
indicados.

| Servicio | Puerto TCP habitual | Ejemplo |
| --- | --- | --- |
| HTTP | 80 | `telnet servidor 80` |
| HTTPS | 443 | `telnet servidor 443` |
| RDP | 3389 | `telnet servidor 3389` |
| SMB | 445 | `telnet servidor 445` |
| SMTP | 25 | `telnet servidor 25` |
| DNS sobre TCP | 53 | `telnet servidor 53` |
| LDAP | 389 | `telnet servidor 389` |
| LDAPS | 636 | `telnet servidor 636` |

La prueba no valida el protocolo de aplicación. Por ejemplo, conectarse
al puerto 443 no equivale a completar una negociación TLS ni a comprobar
que una página web responde correctamente.

## ¿Por qué Telnet muestra una pantalla negra?

Uno de los comportamientos que más confusión genera al utilizar Telnet
en Windows es que, después de ejecutar un comando, la terminal puede
quedarse en negro, sin mostrar un mensaje de confirmación.

Por ejemplo:

```cmd
telnet 172.27.219.169 3389
```

Si la conexión TCP se establece, Telnet puede dejar la pantalla en
blanco esperando datos del servicio remoto o entrada del usuario. No
todos los servicios envían un mensaje de bienvenida (*banner*).

Por tanto, una pantalla negra **puede indicar que la conexión TCP se
estableció correctamente**, pero no es una confirmación visual
suficiente para diagnosticar el servicio. Debemos considerar el puerto
utilizado y el comportamiento del servicio remoto.

Si el cliente no logra establecer la conexión, normalmente mostrará un
mensaje indicando que no puede abrirla.

### Cómo salir de una sesión Telnet

Para cerrar la sesión:

1.  Presiona `Ctrl + ]`.
2.  Cuando aparezca el indicador `Microsoft Telnet>`, escribe:

``` text
quit
```

## Reemplazar Telnet con PowerShell

PowerShell incluye herramientas que permiten probar conectividad y
obtener resultados estructurados. Para comprobar puertos TCP, la
alternativa más directa es `Test-NetConnection`.

### Test-NetConnection: comprobar un puerto TCP

La sintaxis básica es:

```powershell
Test-NetConnection -ComputerName servidor -Port puerto
```

Por ejemplo:

```powershell
Test-NetConnection -ComputerName 172.27.219.169 -Port 3389
```

En el resultado, busca la propiedad:

``` text
TcpTestSucceeded : True
```

-   `True`: se pudo establecer una conexión TCP con el destino y puerto
    indicados.
-   `False`: no se pudo establecer la conexión. Puede deberse a un
    puerto cerrado, un firewall, un problema de enrutamiento, un destino
    inaccesible u otra restricción.

Una prueba exitosa no garantiza que el servicio esté operativo a nivel
de aplicación.

### Mostrar únicamente True o False

Cuando solo necesitamos el resultado de la prueba, podemos utilizar
`-InformationLevel Quiet`:

```powershell
Test-NetConnection -ComputerName 172.27.219.169 -Port 3389 -InformationLevel Quiet
```

Esto resulta especialmente práctico en scripts y tareas de
automatización.

### Comprobar varios puertos

El siguiente ejemplo revisa varios puertos de un servidor:

```powershell
$Server = "DC01"

$Ports = 53, 88, 135, 389, 445, 636, 3268, 3269, 3389

$Report = foreach ($Port in $Ports) {
    $Result = Test-NetConnection `
        -ComputerName $Server `
        -Port $Port `
        -InformationLevel Quiet

    [PSCustomObject]@{
        Servidor = $Server
        Puerto   = $Port
        Estado   = if ($Result) { "Disponible" } else { "No disponible" }
    }
}

$Report | Format-Table -AutoSize
```

Para guardar el informe en CSV:

```powershell
$Report | Export-Csv `
    -Path ".\Reporte-Puertos.csv" `
    -NoTypeInformation `
    -Encoding UTF8
```

### Consultar más información de la conexión

Sin utilizar `-InformationLevel Quiet`, `Test-NetConnection` devuelve
información adicional, como la dirección remota, la dirección de origen,
la interfaz utilizada y el resultado de la prueba TCP.

También puedes solicitar información de diagnóstico:

```powershell
Test-NetConnection -ComputerName servidor.dominio.local -Port 443 -InformationLevel Detailed
```

## Otras herramientas de PowerShell para diagnosticar redes

Telnet se limita a intentar establecer una conexión TCP. PowerShell
dispone de otros comandos para investigar distintos aspectos de la
conectividad.

### Test-Connection: comprobar conectividad ICMP

`Test-Connection` permite enviar solicitudes ICMP, de forma similar al
comando `ping`.

```powershell
Test-Connection -ComputerName google.com -Count 4
```

Para obtener un resultado booleano:

```powershell
Test-Connection -ComputerName DC01 -Count 2 -Quiet
```

**Diferencia importante:** ICMP y TCP son pruebas distintas. Un equipo
puede bloquear solicitudes ICMP y, aun así, aceptar conexiones TCP en
determinados puertos. Por eso, que `ping` falle no significa
necesariamente que el servidor esté fuera de servicio.

### Resolve-DnsName: comprobar resolución DNS

Para comprobar si un nombre se resuelve correctamente:

```powershell
Resolve-DnsName google.com
```

Consultar un registro A:

```powershell
Resolve-DnsName google.com -Type A
```

Consultar registros MX:

```powershell
Resolve-DnsName microsoft.com -Type MX
```

En Active Directory podemos comprobar los registros SRV utilizados para
localizar controladores de dominio:

```powershell
Resolve-DnsName `
    -Name "_ldap._tcp.dc._msdcs.dominio.local" `
    -Type SRV
```

### Get-NetTCPConnection: consultar conexiones TCP locales

Este cmdlet permite consultar las conexiones TCP del equipo local:

```powershell
Get-NetTCPConnection
```

Mostrar únicamente las conexiones establecidas:

```powershell
Get-NetTCPConnection -State Established
```

Consultar los puertos TCP que están escuchando:

```powershell
Get-NetTCPConnection -State Listen
```

Consultar conexiones asociadas al puerto local 3389:

```powershell
Get-NetTCPConnection -LocalPort 3389
```

Para identificar el proceso asociado a una conexión:

```powershell
Get-NetTCPConnection -LocalPort 3389 |
    ForEach-Object {
        Get-Process -Id $_.OwningProcess
    }
```

A diferencia de `Test-NetConnection`, este comando consulta el estado de
las conexiones TCP del propio equipo; no prueba directamente un puerto
remoto.

### Get-NetUDPEndpoint: consultar endpoints UDP locales

Para consultar los endpoints UDP del equipo:

```powershell
Get-NetUDPEndpoint
```

Por ejemplo:

```powershell
Get-NetUDPEndpoint -LocalPort 53
```

Este comando muestra información local. No confirma que un servicio UDP
remoto esté respondiendo.

### Invoke-WebRequest: probar servicios HTTP y HTTPS

Si queremos comprobar un servicio web, una conexión TCP no es
suficiente. Podemos realizar una solicitud HTTP:

```powershell
Invoke-WebRequest -Uri "https://www.microsoft.com"
```

Para consultar el código de estado HTTP:

```powershell
(Invoke-WebRequest -Uri "https://www.microsoft.com").StatusCode
```

También podemos utilizar el método `HEAD`:

```powershell
Invoke-WebRequest `
    -Uri "https://www.microsoft.com" `
    -Method Head
```

Esta prueba permite comprobar la respuesta HTTP del servidor, además de
la conectividad TCP.

## ¿Y si necesito administrar un servidor remotamente?

Es importante distinguir entre probar un puerto y abrir una sesión de
administración remota.

Telnet no es recomendable para administrar servidores porque no cifra la
comunicación. En Windows existen dos alternativas especialmente
relevantes: PowerShell Remoting y SSH.

### PowerShell Remoting con WinRM

PowerShell Remoting permite ejecutar comandos en otros equipos Windows.

WinRM utiliza normalmente estos puertos:

| Transporte | Puerto predeterminado |
| --- | --- |
| HTTP | 5985 |
| HTTPS | 5986 |

Para habilitar PowerShell Remoting en un equipo Windows compatible,
ejecuta PowerShell como administrador:

```powershell
Enable-PSRemoting -Force
```

Para comprobar la conectividad con WinRM:

```powershell
Test-NetConnection -ComputerName SRV01 -Port 5985
```

Para establecer una sesión remota:

```powershell
Enter-PSSession -ComputerName SRV01
```

Para ejecutar un comando sin abrir una sesión interactiva:

```powershell
Invoke-Command -ComputerName SRV01 -ScriptBlock {
    Get-Service
}
```

La configuración de WinRM, los permisos, el firewall y las políticas de
autenticación deben permitir la conexión. En entornos de dominio, la
configuración puede integrarse con las políticas de la organización.

### SSH en Windows

SSH es un protocolo de administración remota cifrado que se utiliza
ampliamente en Linux y también está disponible para Windows mediante
OpenSSH.

Comprobar si el cliente OpenSSH está instalado:

```powershell
Get-WindowsCapability -Online -Name OpenSSH.Client*
```

Instalarlo si es necesario:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

Conectarse a un servidor remoto:

```powershell
ssh usuario@192.168.1.100
```

Para comprobar si el puerto SSH está disponible:

```powershell
Test-NetConnection -ComputerName 192.168.1.100 -Port 22
```

Para utilizar SSH como mecanismo de administración remota de Windows,
también debe estar instalado y configurado OpenSSH Server en el equipo
de destino.

## Comparación de herramientas

| Necesidad | Herramienta |
| --- | --- |
| Comprobar un puerto TCP remoto | `Test-NetConnection` |
| Comprobar conectividad ICMP | `Test-Connection` |
| Consultar registros DNS | `Resolve-DnsName` |
| Ver conexiones TCP locales | `Get-NetTCPConnection` |
| Consultar endpoints UDP locales | `Get-NetUDPEndpoint` |
| Probar una respuesta HTTP/HTTPS | `Invoke-WebRequest` |
| Administrar Windows remotamente | PowerShell Remoting |
| Administrar mediante SSH | `ssh` |

## Laboratorio práctico: diagnosticar un controlador de dominio

Vamos a utilizar un escenario habitual en una infraestructura Windows
Server.

Tenemos un controlador de dominio llamado `DC01.dominio.local` y
queremos comprobar si podemos establecer conexiones TCP con algunos de
sus servicios.

Primero, comprobamos la resolución DNS:

```powershell
Resolve-DnsName DC01.dominio.local
```

Después, probamos los puertos principales:

```powershell
$DC = "DC01.dominio.local"

$Services = @(
    @{Name = "DNS"; Port = 53}
    @{Name = "Kerberos"; Port = 88}
    @{Name = "RPC Endpoint Mapper"; Port = 135}
    @{Name = "LDAP"; Port = 389}
    @{Name = "SMB"; Port = 445}
    @{Name = "LDAPS"; Port = 636}
    @{Name = "Global Catalog"; Port = 3268}
    @{Name = "Global Catalog SSL"; Port = 3269}
)

$Report = foreach ($Service in $Services) {
    $Result = Test-NetConnection `
        -ComputerName $DC `
        -Port $Service.Port `
        -InformationLevel Quiet

    [PSCustomObject]@{
        Controlador = $DC
        Servicio    = $Service.Name
        Puerto      = $Service.Port
        Resultado   = if ($Result) { "OK" } else { "ERROR" }
    }
}

$Report | Format-Table -AutoSize
```

Este laboratorio permite identificar si se pueden establecer conexiones
TCP con los puertos indicados. No constituye una validación completa del
funcionamiento de Active Directory: para ello también hay que revisar
DNS, los servicios, los registros de eventos y otros requisitos de
comunicación, incluidos los puertos RPC dinámicos cuando corresponda.

## Conclusiones

Telnet sigue siendo útil para comprender cómo se establece una conexión
TCP y para realizar pruebas sencillas de conectividad. Sin embargo, su
uso como herramienta de administración remota no es recomendable debido
a la ausencia de cifrado.

En Windows, PowerShell ofrece alternativas más completas:

-   `Test-NetConnection` permite comprobar puertos TCP y obtener un
    resultado claro.
-   `Test-Connection` permite comprobar conectividad ICMP.
-   `Resolve-DnsName` ayuda a diagnosticar problemas de resolución DNS.
-   `Get-NetTCPConnection` permite inspeccionar las conexiones TCP
    locales.
-   `Invoke-WebRequest` permite comprobar respuestas HTTP y HTTPS.
-   PowerShell Remoting y SSH permiten administrar equipos remotamente
    mediante mecanismos más apropiados.

La próxima vez que una sesión Telnet se quede en una pantalla negra,
recuerda que eso puede significar que la conexión TCP se estableció y
que el servicio simplemente no envía información inicial. Para obtener
una confirmación más clara, utiliza `Test-NetConnection`.

## 📽️ Video completo

{{< youtube qoExEAmQxMQ >}}

## Documentación oficial

-   [Test-NetConnection --- Microsoft
    Learn](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection)
-   [Test-Connection --- Microsoft
    Learn](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/test-connection)
-   [Resolve-DnsName --- Microsoft
    Learn](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)
-   [Get-NetTCPConnection --- Microsoft
    Learn](https://learn.microsoft.com/powershell/module/nettcpip/get-nettcpconnection)
-   [PowerShell Remoting --- Microsoft
    Learn](https://learn.microsoft.com/powershell/scripting/learn/remoting/)
-   [OpenSSH en Windows --- Microsoft
    Learn](https://learn.microsoft.com/windows-server/administration/openssh/openssh_overview)
