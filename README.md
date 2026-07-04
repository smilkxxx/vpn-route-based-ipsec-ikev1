# VPN Site-to-Site Basada en Enrutamiento (Route-Based VPN) con IPSec IKEv1

## Descripción

En esta práctica se implementó una VPN Site-to-Site basada en enrutamiento utilizando IPSec con IKEv1 sobre routers Cisco CSR1000v IOS XE 16.7.1. A diferencia de una VPN basada en políticas, esta implementación utiliza una Virtual Tunnel Interface (VTI), permitiendo que el tráfico sea encaminado a través de una interfaz lógica protegida por IPSec.

---

# Objetivo

Implementar una VPN Site-to-Site basada en enrutamiento utilizando IPSec con IKEv1 para establecer una comunicación segura entre dos redes privadas mediante una Virtual Tunnel Interface (VTI).

---

# Topología

![Topología](capturas/topologia.png)

La topología está compuesta por:

- Router R1
- Router ISP
- Router R2
- Switch LAN 1
- Switch LAN 2
- PC1
- PC2

---

# Direccionamiento IP

## Router R1

| Interfaz | Dirección |
|----------|-----------|
| GigabitEthernet1 | 200.1.1.1/30 |
| GigabitEthernet2 | 192.168.10.1/24 |
| Tunnel0 | 10.10.10.1/30 |

---

## Router ISP

| Interfaz | Dirección |
|----------|-----------|
| GigabitEthernet1 | 200.1.1.2/30 |
| GigabitEthernet2 | 200.1.2.2/30 |

---

## Router R2

| Interfaz | Dirección |
|----------|-----------|
| GigabitEthernet1 | 200.1.2.1/30 |
| GigabitEthernet2 | 192.168.20.1/24 |
| Tunnel0 | 10.10.10.2/30 |

---

## Equipos finales

### PC1

**IP:** 192.168.10.10/24

**Gateway:** 192.168.10.1

### PC2

**IP:** 192.168.20.10/24

**Gateway:** 192.168.20.1

---

# Parámetros utilizados

| Parámetro | Valor |
|-----------|-------|
| Tipo VPN | Site-to-Site Basada en Enrutamiento |
| IKE | Version 1 |
| Encriptación | AES-256 |
| Hash | SHA-256 |
| Grupo DH | 14 |
| Autenticación | Pre-Shared Key |
| Clave Compartida | Cisco123 |
| IPSec | ESP-AES-256 / ESP-SHA256-HMAC |
| Tipo de túnel | Virtual Tunnel Interface (VTI) |

---

# Configuración

La configuración completa de los dispositivos se encuentra disponible en la carpeta **scripts** del repositorio.

- ISP
- Router R1
- Router R2

---

# Funcionamiento

La VPN Site-to-Site basada en enrutamiento utiliza una Virtual Tunnel Interface (VTI) para transportar el tráfico entre ambas sedes. La interfaz Tunnel0 es protegida mediante IPSec utilizando IKEv1, permitiendo que las rutas hacia las redes remotas se envíen directamente a través del túnel.

Cuando un equipo de la red **192.168.10.0/24** envía tráfico hacia la red **192.168.20.0/24**, los paquetes son encaminados por la interfaz Tunnel0, protegidos mediante IPSec y enviados de forma segura a través de la red pública hasta llegar a la sede remota.

---

# Evidencias

## Topología

![Topología](capturas/topologia.png)

---

## Comunicación entre LANs

![Ping](capturas/ping.png)

La conectividad fue validada realizando un **ping desde la PC1 (192.168.10.10) hacia la PC2 (192.168.20.10)**, comprobando el correcto funcionamiento de la VPN Site-to-Site basada en enrutamiento utilizando IPSec con IKEv1.

---

# Verificación

El funcionamiento de la VPN fue comprobado mediante pruebas de conectividad entre los equipos finales, verificando la comunicación exitosa entre ambas redes LAN a través de la interfaz de túnel protegida por IPSec.

---

# Video demostrativo

La demostración del funcionamiento de la VPN Site-to-Site basada en enrutamiento utilizando IPSec con IKEv1 se encuentra disponible en el siguiente enlace:

https://youtu.be/hZGoucF9r5A

---

# Autor

**Alvaro Baez Tavera**

**Matrícula:** 20211150

**Instituto Tecnológico de las Américas (ITLA)**

**Tecnólogo en Ciberseguridad**
