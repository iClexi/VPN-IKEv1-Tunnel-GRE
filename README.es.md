<p align="right"><a href="README.md">English</a></p>

<h1 align="center">VPN de sitio a sitio con túnel GRE sobre IPsec e IKEv1</h1>

[Video](https://youtu.be/opI3pn_s4aI) · [Informe técnico (PDF)](docs/Documentacion%20Tecnica%20Profesional.pdf) · [Configuraciones](scripts/)

> Las capturas corresponden a la prueba original. En esta edición se han ocultado los datos de identificación. Los archivos de configuración contienen marcadores en los campos privados. Úsalos como referencia.

R1 y R2 conectan las dos LAN mediante un túnel GRE en GNS3. Las listas de acceso de la WAN identifican el protocolo GRE `47` entre las direcciones públicas. IKEv1 negocia las asociaciones de seguridad e IPsec protege los paquetes encapsulados.

## Índice

1. [Descripción general](#descripción-general)
2. [Objetivo del laboratorio](#objetivo-del-laboratorio)
3. [Topología de GNS3](#topología-de-gns3)
4. [Estructura del repositorio](#estructura-del-repositorio)
5. [Conceptos utilizados](#conceptos-utilizados)
6. [Comparación con los modos anteriores](#comparación-con-los-modos-anteriores)
7. [Direccionamiento IP](#direccionamiento-ip)
8. [VLANs utilizadas](#vlans-utilizadas)
9. [Parámetros usados](#parámetros-usados)
10. [Tráfico protegido por IPSec](#tráfico-protegido-por-ipsec)
11. [Configuración](#configuración)
12. [Explicación de los scripts](#explicación-de-los-scripts)
13. [Funcionamiento técnico](#funcionamiento-técnico)
14. [Pruebas de funcionamiento](#pruebas-de-funcionamiento)
15. [Comandos de verificación](#comandos-de-verificación)
16. [Resultado esperado](#resultado-esperado)
17. [Resultado](#resultado)

## Descripción general

Este repositorio contiene la configuración, evidencias y documentación de una **VPN IPSec IKEv1 Site-to-Site con túnel GRE**.

La finalidad del laboratorio es permitir la comunicación entre dos redes LAN diferentes:

```text
LAN A: 192.168.45.0/24
LAN B: 192.168.84.0/24
```

Para lograr esto se configuró un túnel GRE entre R1 y R2. Luego ese túnel GRE fue protegido con IPSec utilizando IKEv1.

```text
GRE crea el túnel.
IPSec protege el túnel.
IKEv1 negocia la seguridad de IPSec.
```

## Objetivo del laboratorio

El objetivo principal de este laboratorio es configurar y validar una VPN Site-to-Site punto a punto utilizando un túnel GRE protegido con IPSec IKEv1.

- Una topología con dos routers peers.
- Un router ISP como red intermedia.
- Una LAN en cada extremo.
- Un túnel GRE entre R1 y R2.
- Direccionamiento lógico para la interfaz Tunnel0.
- Rutas estáticas hacia las redes remotas por medio del túnel GRE.
- IKEv1 para la negociación de seguridad.
- IPSec para proteger el tráfico GRE.
- Crypto map aplicado en la interfaz WAN.
- Pruebas de conectividad entre PC-A y PC-B.
- Verificación del túnel, de IKEv1 y de IPSec mediante comandos show.

## Topología de GNS3

```text
PC-A --- SW1 --- R1 --- ISP --- R2 --- SW2 --- PC-B
```

![Topología general](images/01-topologia-general-vpn-ikev1-tunnel-gre.png)

El diagrama identifica las dos LAN y las WAN que conecta el ISP. Para seguir un paquete, distingue la dirección final de PC-B, el siguiente salto de la ruta por GRE y el destino WAN del túnel. Los tres aparecen por separado en la configuración de R1.

## Estructura del repositorio

| Carpeta | Contenido de la práctica |
| --- | --- |
| [`scripts/`](scripts/) | Routers, switches, estaciones y una lista de consultas para cotejar las rutas y el túnel GRE. |
| [`images/`](images/) | Topología y evidencias de la práctica. La guía enlaza 26 imágenes junto a los pasos que ilustran. |
| `docs/` | Informe técnico enlazado en la cabecera y traducción de la licencia. |

### Archivos por equipo

- **ISP** · [`ISP.cfg`](scripts/ISP.cfg)
- **PC-A** · [`PC-A.cfg`](scripts/PC-A.cfg)
- **PC-B** · [`PC-B.cfg`](scripts/PC-B.cfg)
- **R1** · [`R1-IKEv1-Tunnel-GRE.cfg`](scripts/R1-IKEv1-Tunnel-GRE.cfg)
- **R2** · [`R2-IKEv1-Tunnel-GRE.cfg`](scripts/R2-IKEv1-Tunnel-GRE.cfg)
- **SW1** · [`SW1.cfg`](scripts/SW1.cfg)
- **SW2** · [`SW2.cfg`](scripts/SW2.cfg)
- **Comandos de verificación** · [`Verification-Commands.txt`](scripts/Verification-Commands.txt)

## Conceptos utilizados

### VPN

Una VPN, o red privada virtual, permite establecer comunicación segura entre dos puntos a través de una red que no necesariamente es confiable. En este laboratorio, la red intermedia está representada por el router ISP.

La VPN permite que la LAN A y la LAN B se comuniquen como si estuvieran conectadas de forma privada, aunque el tráfico atraviese una red intermedia.

### VPN Site-to-Site

Esta VPN de sitio a sitio conecta las dos redes locales del laboratorio.

```text
LAN A detrás de R1
LAN B detrás de R2
```

Esto simula un escenario donde dos sucursales de una empresa necesitan comunicarse de forma segura.

### GRE

GRE significa Generic Routing Encapsulation. Es un protocolo que permite crear un túnel lógico entre dos routers.

En este entorno, GRE se usa para crear la interfaz `Tunnel0` entre R1 y R2:

```text
R1 Tunnel0: 172.16.84.1/30
R2 Tunnel0: 172.16.84.2/30
```

GRE encapsula los paquetes que las rutas dirigen a la interfaz virtual. IPsec aporta el cifrado.

### IPSec

IPSec es el conjunto de protocolos encargado de proteger el tráfico IP mediante cifrado, autenticación e integridad.

La ACL selecciona los paquetes GRE que IPsec protege entre las WAN de los routers.

```text
R1 WAN: 20.25.8.46
R2 WAN: 20.25.8.50
```

Esto significa que el tráfico de las LANs viaja dentro de GRE, y GRE viaja protegido por IPSec.

### IKEv1

IKEv1 se encarga de negociar los parámetros de seguridad entre R1 y R2 antes de que IPSec pueda proteger el tráfico.

En este entorno se utilizó:

- AES 256 para cifrado.
- SHA para integridad.
- Autenticación por clave precompartida.
- Diffie-Hellman grupo 14.
- Lifetime de 86400 segundos.

Las columnas `state` y `status` de IKEv1 muestran el estado de la negociación. La protección del tráfico se contrasta con los contadores IPsec.

```text
QM_IDLE ACTIVE
```

## Comparación con los modos anteriores

### VPN Policy-Based

En la VPN por políticas, una ACL selecciona el tráfico entre las LAN. El mapa criptográfico de la WAN hace referencia a esa ACL.

```text
Policy-Based = ACL entre LANs + Crypto Map
```

En ese modo no se usa `Tunnel0`. El tráfico se cifra si coincide con la ACL de tráfico interesante.

### VPN Route-Based

En la VPN por rutas, las rutas estáticas seleccionan una interfaz virtual de túnel (VTI) con un perfil IPsec.

```text
Route-Based = Tunnel0 VTI + IPSec Profile + Rutas
```

La VTI usa IPsec directamente, sin encapsulación GRE.

### VPN con Túnel GRE

En este laboratorio, la ruta elige `Tunnel0` y GRE encapsula el paquete. El mapa de la WAN selecciona ese tráfico GRE para IPsec.

```text
Tunnel GRE = Tunnel0 GRE + Rutas + Crypto Map protegiendo GRE
```

La diferencia principal es que aquí GRE crea el túnel, e IPSec cifra el tráfico GRE. En la salida de `show crypto ipsec sa`, el tráfico protegido aparece como protocolo `47`, que corresponde a GRE.

## Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Función |
|---|---|---|---|
| PC-A | e0 | 192.168.45.10/24 | Host de la LAN A |
| R1 | Gi0/1 | 192.168.45.1/24 | Gateway de la LAN A |
| R1 | Gi0/0 | 20.25.8.46/30 | WAN hacia ISP |
| R1 | Tunnel0 | 172.16.84.1/30 | Extremo local del túnel GRE |
| ISP | Gi0/0 | 20.25.8.45/30 | Enlace hacia R1 |
| ISP | Gi0/1 | 20.25.8.49/30 | Enlace hacia R2 |
| R2 | Gi0/0 | 20.25.8.50/30 | WAN hacia ISP |
| R2 | Gi0/1 | 192.168.84.1/24 | Gateway de la LAN B |
| R2 | Tunnel0 | 172.16.84.2/30 | Extremo remoto del túnel GRE |
| PC-B | e0 | 192.168.84.10/24 | Host de la LAN B |

La red `172.16.84.0/30` se utiliza únicamente para el túnel GRE. No pertenece a la LAN A, no pertenece a la LAN B y tampoco pertenece a la red del ISP. Su función es permitir que R1 y R2 tengan un enlace lógico punto a punto.

## VLANs utilizadas

Aunque la VPN se configura en los routers, los switches mantienen separadas las redes locales mediante VLANs.

| Switch | VLAN | Nombre | Uso |
|---|---:|---|---|
| SW1 | 10 | LAN_A | Segmento local del sitio A |
| SW2 | 20 | LAN_B | Segmento local del sitio B |

SW1 conecta la PC-A con R1 en la VLAN 10. SW2 conecta la PC-B con R2 en la VLAN 20.

## Parámetros usados

| Parámetro | Valor usado | Descripción |
|---|---|---|
| Tipo de VPN | IPSec Site-to-Site | VPN entre dos sitios remotos |
| Diseño | GRE + IPSec | GRE crea el túnel e IPSec lo protege |
| Versión IKE | IKEv1 | Negociación ISAKMP clásica |
| Autenticación | Pre-Shared Key | Ambos peers usan la misma clave |
| Clave | `<LAB_KEY>` | Clave compartida entre R1 y R2 |
| Cifrado IKE | AES-256 | Cifrado para la negociación IKEv1 |
| Hash | SHA | Integridad de la fase IKE |
| Diffie-Hellman | Grupo 14 | Intercambio seguro de llaves |
| Lifetime | 86400 segundos | Tiempo de vida de la política ISAKMP |
| Túnel | GRE | Túnel lógico entre R1 y R2 |
| Red GRE | 172.16.84.0/30 | Red lógica del túnel |
| Transform-set | TS-IKEV1-GRE | Conjunto de transformaciones IPSec |
| IPSec | ESP-AES 256 / ESP-SHA-HMAC | Cifrado e integridad del tráfico protegido |
| Modo IPSec | Transport | Protege el tráfico GRE entre las WAN |
| ACL | 120 | Identifica el tráfico GRE protegido |
| Crypto map | MAP-IKEV1-GRE | Aplica IPSec sobre la interfaz WAN |

## Tráfico protegido por IPSec

En este entorno, IPSec protege el tráfico GRE entre las interfaces WAN de los routers.

| Router | ACL | Tráfico protegido |
|---|---:|---|
| R1 | 120 | permit gre host 20.25.8.46 host 20.25.8.50 |
| R2 | 120 | permit gre host 20.25.8.50 host 20.25.8.46 |

Lee `permit gre host` de izquierda a derecha. La primera dirección es la WAN local y la segunda es la remota. En el interior del paquete GRE siguen viajando las direcciones de las LAN.

## Configuración

Los bloques del editor muestran las instrucciones preparadas para el laboratorio. Las capturas de IOS y VPCS documentan los resultados. `<LAB_KEY>` sustituye la clave en los ejemplos. Evita incluir valores reales en las salidas que compartas.

### Configuración básica de R1

Primero se configuró el nombre del router y se desactivó la búsqueda DNS automática:

```cisco
hostname R1-IKEv1-GRE-Tunnel
no ip domain-lookup
```

El nombre del indicador identifica a R1. Los archivos incluyen `no ip domain-lookup` para desactivar la resolución automática. La captura posterior de R2 muestra un intento de resolución en la consola de ese equipo.

### Configuración de la interfaz WAN de R1

La interfaz WAN de R1 conecta hacia el ISP:

```cisco
interface GigabitEthernet0/0
 description WAN-HACIA-ISP-G0/0
 ip address 20.25.8.46 255.255.255.252
 no shutdown
```

Esta interfaz usa la IP `20.25.8.46/30`. Esa dirección es importante porque funciona como origen real del túnel GRE y como endpoint local para IPSec.

### Configuración de la interfaz LAN de R1

La interfaz LAN de R1 conecta hacia SW1 y funciona como gateway de PC-A:

```cisco
interface GigabitEthernet0/1
 description LAN-A-HACIA-SW1-G0/0
 ip address 192.168.45.1 255.255.255.0
 no shutdown
```

PC-A usa `192.168.45.1` como puerta de enlace para comunicarse con la LAN B.

### Ruta por defecto hacia el ISP

R1 necesita una ruta por defecto para poder alcanzar la WAN de R2 a través del ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 20.25.8.45
```

Sin esta ruta, R1 no tendría forma de llegar a `20.25.8.50`, que es la IP WAN de R2.

#### Configurar las interfaces físicas de R1

Configura `20.25.8.46/30` y `192.168.45.1/24`. La ruta por `20.25.8.45` permite alcanzar la dirección pública de R2 antes de activar GRE.

![Configurar las interfaces físicas de R1](images/steps/set-the-two-physical-interfaces-on-r1.png)

### Configuración del túnel GRE en R1

El túnel GRE se configuró en la interfaz `Tunnel0`:

```cisco
interface Tunnel0
 description TUNEL-GRE-HACIA-R2
 ip address 172.16.84.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 20.25.8.50
 tunnel mode gre ip
 no shutdown
```

La IP `172.16.84.1/30` identifica a R1 dentro del túnel GRE.

El comando `tunnel source GigabitEthernet0/0` indica que el túnel sale por la WAN de R1.

El comando `tunnel destination 20.25.8.50` indica que el túnel termina en la WAN de R2.

El comando `tunnel mode gre ip` especifica que el túnel será GRE sobre IPv4.

### Ruta hacia la LAN B por el túnel GRE

Para que R1 pueda llegar a la LAN B, se configuró una ruta estática hacia el extremo remoto del túnel:

```cisco
ip route 192.168.84.0 255.255.255.0 172.16.84.2
```

Esta ruta indica que todo el tráfico destinado a `192.168.84.0/24` debe enviarse hacia `172.16.84.2`, que es el Tunnel0 de R2.

#### Enrutar la LAN remota por GRE

La dirección resaltada `172.16.84.1/30` pertenece a R1. Para llegar a `192.168.84.0/24`, el siguiente salto es `172.16.84.2` en GRE. El destino externo del túnel es `20.25.8.50` en la WAN.

![Enrutar la LAN remota por GRE](images/steps/route-the-remote-lan-through-gre.png)

### Configuración de IKEv1

En R1 se configuró una política IKEv1:

```cisco
crypto isakmp policy 10
 encr aes 256
 hash sha
 authentication pre-share
 group 14
 lifetime 86400
```

Este bloque define los parámetros de seguridad usados para la negociación:

- `encr aes 256`: usa AES de 256 bits para cifrado.
- `hash sha`: usa SHA para integridad.
- `authentication pre-share`: usa clave precompartida.
- `group 14`: usa Diffie-Hellman grupo 14.
- `lifetime 86400`: define el tiempo de vida de la negociación.

#### Configurar la política 10 de IKEv1

R1 usa `encr aes 256`, `hash sha`, autenticación con clave compartida y grupo `14`. Ambos extremos usan una duración de `86400` segundos.

![Configurar la política 10 de IKEv1](images/steps/set-ikev1-policy-10.png)

### Clave precompartida

La clave precompartida se configuró apuntando hacia la WAN de R2:

```cisco
crypto isakmp key <LAB_KEY> address 20.25.8.50
```

La misma clave debe existir en R2 apuntando hacia la WAN de R1. Si la clave no coincide, IKEv1 no levanta correctamente.

### Transform-set IPSec

El transform-set define cómo IPSec protegerá el tráfico:

```cisco
crypto ipsec transform-set TS-IKEV1-GRE esp-aes 256 esp-sha-hmac
 mode transport
```

Se usa `mode transport` porque IPSec está protegiendo tráfico GRE entre dos endpoints WAN. GRE ya encapsula el tráfico de las LANs, e IPSec protege ese paquete GRE.

### ACL para proteger GRE

La ACL 120 identifica el tráfico GRE que debe ser protegido por IPSec:

```cisco
access-list 120 remark PROTEGER_TRAFICO_GRE_ENTRE_R1_Y_R2
access-list 120 permit gre host 20.25.8.46 host 20.25.8.50
```

Esta ACL no selecciona directamente `192.168.45.0/24` hacia `192.168.84.0/24`. En este entorno, la ACL selecciona GRE entre `20.25.8.46` y `20.25.8.50`.

#### Seleccionar GRE entre las direcciones WAN

El conjunto de transformaciones usa `mode transport`. La ACL `120` selecciona paquetes GRE de `20.25.8.46` a `20.25.8.50`.

![Seleccionar GRE entre las direcciones WAN](images/steps/match-gre-between-the-wan-endpoints.png)

### Crypto map para proteger GRE

El crypto map une el peer remoto, el transform-set y la ACL 120:

```cisco
crypto map MAP-IKEV1-GRE 10 ipsec-isakmp
 description IPSEC-PROTEGIENDO-GRE-HACIA-R2
 set peer 20.25.8.50
 set transform-set TS-IKEV1-GRE
 match address 120
```

Este crypto map indica que el tráfico GRE identificado por la ACL 120 será protegido con IPSec hacia el peer `20.25.8.50`.

### Aplicación del crypto map en la WAN

Finalmente, el crypto map se aplicó en la interfaz WAN:

```cisco
interface GigabitEthernet0/0
 crypto map MAP-IKEV1-GRE
```

Esto es obligatorio porque el tráfico GRE sale por la interfaz WAN de R1. Si el crypto map no se aplica en la WAN, IPSec no protege el túnel.

#### Aplicar el mapa criptográfico en R1

En R1, `match address 120` asocia la ACL al mapa `MAP-IKEV1-GRE`. El mismo nombre aparece bajo `GigabitEthernet0/0` y en la salida de IPsec. La plantilla termina con `write memory`.

![Aplicar el mapa criptográfico en R1](images/steps/attach-the-crypto-map-to-r1.png)

## Explicación de los scripts

Los apartados identifican los equipos por función. Para ubicar sus archivos en la carpeta de configuraciones, busca los sufijos `R1-IKEv1-Tunnel-GRE_P3.cfg` y `R2-IKEv1-Tunnel-GRE_P3.cfg`. Los nombres de consola terminan en `GRE-Tunnel`.

### R1 y la salida hacia LAN B

Este script configura a R1 como peer principal de la VPN GRE sobre IPSec.

En R1 se configura:

- Interfaz WAN hacia el ISP.
- Interfaz LAN hacia SW1.
- Ruta por defecto hacia el ISP.
- Interfaz `Tunnel0` en modo GRE.
- Ruta hacia la LAN B por el túnel GRE.
- Política IKEv1.
- Clave precompartida hacia R2.
- Transform-set IPSec en modo transport.
- ACL 120 para proteger tráfico GRE.
- Crypto map aplicado en la WAN.

### R2 y la ruta de retorno

Este script configura a R2 como el segundo peer de la VPN.

En R2 se usa la misma lógica que en R1, pero en sentido contrario. R2 usa `172.16.84.2/30` en Tunnel0, apunta su túnel hacia `20.25.8.46` y enruta la LAN A por `172.16.84.1`.

#### Invertir los extremos del túnel en R2

Asigna `172.16.84.2` a la interfaz GRE y usa `20.25.8.46` como destino del túnel. La LAN A queda accesible por `172.16.84.1`.

![Invertir los extremos del túnel en R2](images/steps/reverse-the-tunnel-endpoints-on-r2.png)

#### Configurar el otro extremo en R2

R2 usa `20.25.8.50` en la WAN y `192.168.84.1` en la LAN. Su siguiente salto predeterminado es `20.25.8.49`.

![Configurar el otro extremo en R2](images/steps/configure-the-other-end-on-r2.png)

#### Invertir el selector GRE en R2

La ACL `120` ahora selecciona el tráfico de `20.25.8.50` a `20.25.8.46`. El mapa criptográfico de R2 usa la IP pública de R1 como par.

![Invertir el selector GRE en R2](images/steps/reverse-the-gre-selector-on-r2.png)

### Router ISP

El ISP solo tiene direccionamiento en sus interfaces:

```text
20.25.8.45/30 hacia R1
20.25.8.49/30 hacia R2
```

No tiene configuración IKEv1, IPSec ni GRE. Su función es simular la red intermedia.

#### Activar los enlaces de tránsito del ISP

Los dos enlaces `/30` terminan en `20.25.8.45` y `20.25.8.49`. Usa `no shutdown` en cada interfaz.

![Activar los enlaces de tránsito del ISP](images/steps/activate-the-isp-transit-links.png)

### Switches de acceso SW1 y SW2

SW1 contiene la VLAN 10 para la LAN A. SW2 contiene la VLAN 20 para la LAN B. Ambos switches trabajan como switches de acceso.

#### Asignar la VLAN 10 en SW1

Asigna las interfaces del router y de la estación a `LAN_A`. Activa PortFast en el puerto de PC-A.

![Asignar la VLAN 10 en SW1](images/steps/assign-vlan-10-to-sw1.png)

#### Asignar la VLAN 20 en SW2

En SW2, asigna los dos puertos de acceso a la VLAN `20`. Las descripciones distinguen el enlace hacia R2 del enlace hacia PC-B.

![Asignar la VLAN 20 en SW2](images/steps/assign-vlan-20-to-sw2.png)

### Equipos PC-A y PC-B

PC-A utiliza la IP `192.168.45.10/24` con gateway `192.168.45.1`.

PC-B utiliza la IP `192.168.84.10/24` con gateway `192.168.84.1`.

Estas PCs se usan para validar la comunicación entre ambas LANs.

## Funcionamiento técnico

Para una solicitud de PC-A hacia PC-B, el diseño prevé el siguiente recorrido.

1. PC-A intenta comunicarse con PC-B.
2. El tráfico llega a R1.
3. R1 revisa su tabla de rutas.
4. R1 encuentra que la LAN B `192.168.84.0/24` se alcanza por `172.16.84.2`.
5. El tráfico entra al túnel GRE.
6. GRE encapsula el tráfico original.
7. La ACL `120` selecciona GRE entre `20.25.8.46` y `20.25.8.50`.
8. Si se necesitan asociaciones de seguridad, los routers las negocian mediante IKEv1.
9. IPSec cifra el tráfico GRE.
10. El tráfico viaja protegido a través del ISP.
11. R2 recibe el tráfico, lo descifra, lo desencapsula y lo entrega a PC-B.
12. La respuesta de PC-B vuelve por el mismo proceso en sentido contrario.

## Pruebas de funcionamiento

### Interfaces de R2

![R2 show ip interface brief](images/02-r2-show-ip-interface-brief.png)

En R2 aparecen en `up/up` la WAN `20.25.8.50`, la LAN `192.168.84.1` y `Tunnel0` con `172.16.84.2`. Esta última dirección es el siguiente salto que R1 usa para la LAN B.

#### Reconocer una búsqueda desde la consola privilegiada

Tras el resumen de interfaces, IOS interpreta `interface` como nombre de equipo en el indicador `#`. Usa `show interface tunnel0` para consultar el túnel en ese modo.

![Reconocer una búsqueda desde la consola privilegiada](images/steps/recognize-a-lookup-at-the-privileged-prompt.png)

### Tunnel0 en R2

![R2 show interface tunnel0](images/03-r2-show-interface-tunnel0.png)

`Tunnel0` figura en `up/up` con `GRE/IP`, origen `20.25.8.50` y destino `20.25.8.46`. Esta vista de R2 identifica los extremos de GRE. Para comprobar el tráfico protegido, busca el protocolo `47` en las asociaciones IPsec.

### Ping del túnel y ruta hacia LAN B

![R1 ping tunnel y ruta](images/04-r1-ping-tunnel-y-route-lan-b.png)

R1 envía cinco ecos desde `172.16.84.1` hacia `172.16.84.2`. La secuencia `.!!!!` y el resumen `80 percent (4/5)` muestran que el primer eco quedó sin respuesta. La captura no establece la causa.

En la misma consola, `show ip route 192.168.84.0` identifica una ruta estática a `192.168.84.0/24` por `172.16.84.2`. El ping anterior llega al router. La prueba desde PC-A comprueba el tramo adicional hasta PC-B.

### IKEv1 levantado

![R1 show crypto isakmp sa](images/05-r1-show-crypto-isakmp-sa.png)

En R1 se ven dos filas IPv4 con las WAN intercambiadas. Ambas muestran `QM_IDLE` y `ACTIVE`. El número de filas describe asociaciones IKEv1 y no cuenta paquetes GRE.

#### Comparar las entradas de IKE en R2

`show crypto isakmp sa` muestra las conexiones `1002` y `1001`. Ambas entradas indican `QM_IDLE` y `ACTIVE`.

![Comparar las entradas de IKE en R2](images/steps/compare-the-ike-entries-on-r2.png)

### IPSec en R2

![R2 show crypto ipsec sa](images/06-r2-show-crypto-ipsec-sa.png)

En R2, `local ident` contiene la WAN de R2 y `remote ident` la de R1. En ambos selectores, el campo `prot` vale `47` y `port` vale `0`. Se observan `4` encapsulaciones y `4` desencapsulaciones.

### IPSec en R1

![R1 show crypto ipsec sa](images/07-r1-show-crypto-ipsec-sa.png)

R1 invierte las WAN y también muestra `4` en `encaps`, `encrypt`, `decaps` y `decrypt`. Los dos routers indican cero errores de envío y recepción en estas vistas. Son contadores de la asociación. La coincidencia numérica con el ping del túnel no permite atribuirle cada paquete.

#### Corregir dos líneas de salida pegadas en la consola

IOS rechaza dos fragmentos de los selectores y marca cada error con `^`. La última línea muestra la orden correcta, `show crypto ipsec sa`. La salida de esa nueva consulta queda fuera de la captura.

![Corregir dos líneas de salida pegadas en la consola](images/steps/correct-two-pasted-output-lines.png)

### Ping PC-A hacia PC-B

#### Diagnosticar el destino inaccesible desde PC-A

`ping 192.168.84.10` devuelve `not reachable`. Al ejecutar `show ip`, PC-A aún tiene `0.0.0.0/0` y puerta de enlace `0.0.0.0`.

![Diagnosticar el destino inaccesible desde PC-A](images/steps/diagnose-the-unreachable-host-on-pc-a.png)

#### Corregir la subred de PC-A

Al principio se asignan a PC-A la dirección y la puerta de enlace de LAN B. La segunda orden, `ip 192.168.45.10/24 192.168.45.1`, devuelve el equipo a LAN A. VPCS confirma ambos valores antes de repetir `ping 192.168.84.10`.

![Corregir la subred de PC-A](images/steps/move-pc-a-back-to-its-own-subnet.png)

La siguiente captura muestra las respuestas tras corregir PC-A.

![PC-A ping PC-B](images/08-pc-a-ping-pc-b.png)

PC-A recibe las secuencias 1 a 5 de PC-B con `ttl=62`. Esta vez la prueba incluye las dos LAN.

### Ping PC-B hacia PC-A

#### Asignar la dirección de la LAN B a PC-B

En PC-B, usa `ip 192.168.84.10/24 192.168.84.1`. La prueba inversa se dirige a `192.168.45.10` en la LAN A.

![Asignar la dirección de la LAN B a PC-B](images/steps/give-pc-b-its-lan-b-address.png)

La salida siguiente corresponde al ping que inició PC-B.

![PC-B ping PC-A](images/09-pc-b-ping-pc-a.png)

Se ven cuatro respuestas de PC-A, desde `icmp_seq=1` hasta `icmp_seq=4`, con `ttl=62`. La imagen termina ahí. Permite confirmar comunicación iniciada en B, pero no determinar el resultado de una quinta solicitud.

## Comandos de verificación

El archivo que termina en `Verification-Commands_P3.txt` agrupa las órdenes por equipo. En los pares de consultas de túnel y rutas, la primera corresponde a R1 y la segunda a R2. Las capturas muestran la prueba y la ruta de R1. Las órdenes inversas quedan como referencia sin una salida equivalente en estas figuras.

### Verificación de interfaces

```cisco
show ip interface brief
show interface tunnel0
```

### Verificación del túnel GRE

```cisco
ping 172.16.84.2 source 172.16.84.1
ping 172.16.84.1 source 172.16.84.2
```

### Verificación de rutas

```cisco
show ip route 192.168.84.0
show ip route 192.168.45.0
```

### Verificación de IKEv1

```cisco
show crypto isakmp sa
```

Resultado de la negociación

```text
QM_IDLE ACTIVE
```

### Verificación de IPSec

```cisco
show crypto ipsec sa
```

Contadores de tráfico

```text
#pkts encaps
#pkts encrypt
#pkts decaps
#pkts decrypt
```

También debe observarse el protocolo `47`, que representa GRE.

### Verificación de conectividad entre LANs

```bash
PC-A> ping 192.168.84.10
PC-B> ping 192.168.45.10
```

## Resultado esperado

- `Tunnel0` aparezca en estado `up/up`.
- El ping entre `172.16.84.1` y `172.16.84.2` responda.
- Las rutas hacia las LAN remotas apunten al túnel GRE.
- `show crypto isakmp sa` muestre `QM_IDLE ACTIVE`.
- `show crypto ipsec sa` muestre contadores mayores que cero.
- El tráfico protegido aparezca como GRE, protocolo `47`.
- PC-A pueda hacer ping a PC-B.
- PC-B pueda hacer ping a PC-A.

## Resultado

PC-A y PC-B recibieron respuestas en los dos sentidos. La ruta seleccionó `Tunnel0`, la sesión llegó a `QM_IDLE` y los selectores de IPsec coincidieron con el protocolo GRE `47`.

### Cómo localizar una interrupción

- Ante `not reachable`, contrasta la [dirección y la puerta de enlace de PC-A](#diagnosticar-el-destino-inaccesible-desde-pc-a) con su LAN antes de revisar los routers.
- Si el [extremo GRE responde](#ping-del-túnel-y-ruta-hacia-lan-b) pero el equipo remoto no, revisa la ruta a la LAN de destino y el siguiente salto de retorno en R2.
- Si IKE está activo y los contadores no cambian durante una prueba nueva, contrasta la [ACL de R2](#invertir-el-selector-gre-en-r2) con los [selectores IPsec](#ipsec-en-r2). Deben coincidir el protocolo `47`, las WAN y el sentido del tráfico.

---

iClexi · [Licencia MIT](docs/LICENSE.es.md)
