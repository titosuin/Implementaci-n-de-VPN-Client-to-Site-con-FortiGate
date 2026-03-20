# 🛡️ Implementación de VPN Client-to-Site con FortiGate 7.0.9

**Estudiante:** Martin Alexander Perez Moya  
**Matrícula:** 2024-2295  
**Institución:** ITLA (Instituto Tecnológico de Las Américas)  
link: https://youtu.be/H3atisPS_fo


---

## 🎯 Objetivo de la Red

El propósito de este laboratorio es diseñar e implementar una solución de **Acceso Remoto Seguro (VPN Client-to-Site)**. El sistema permite que un usuario externo (Windows 10) se conecte de forma cifrada a través de internet simulado hacia la red corporativa protegida por un Firewall FortiGate.

**Objetivos específicos:**
* Configurar un túnel IPsec utilizando protocolos compatibles con licencias de evaluación (Trial).
* Segmentar la red interna en dos subredes LAN utilizando una máscara `/25`.
* Validar la conectividad extremo a extremo mediante herramientas de diagnóstico como `ping` y `tracert`.

---

## 🗺️ Topología y Direccionamiento

La topología se montó en **GNS3**, utilizando un router Cisco IOU como ISP para simular la separación entre la red pública y la privada.


<img width="1269" height="751" alt="image" src="https://github.com/user-attachments/assets/6a59baa3-434f-4c41-8485-56c8d49cc832" />


### Cuadro de Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara | Función |
| :--- | :--- | :--- | :--- | :--- |
| **IOU1 (ISP)** | e0/1 | DHCP | /24 | Enlace a Red Física (Cloud) |
| **IOU1 (ISP)** | e0/0 | 172.16.10.1 | /30 | Gateway WAN |
| **FortiGate** | Port 1 | 172.16.10.2 | /30 | Interfaz WAN |
| **FortiGate** | Port 2 | 10.22.95.1 | /25 | Gateway LAN 2 |
| **FortiGate** | Port 3 | 10.22.95.129 | /25 | Gateway LAN 1 |
| **FortiGate** | Port 4 | 192.168.1.1 | /24 | Gestión (Management) |
| **Windows 10** | NIC | 192.168.50.2 | /30 | Usuario Remoto |
| **VPN Pool** | Virtual | 10.22.200.1-50 | /24 | Rango IPs Clientes VPN |

---

## ⚙️ Configuraciones Utilizadas

### 1. Configuración de VPN IPsec (Phase 1 & 2)
Debido a las restricciones de la licencia Trial en GNS3, se optó por el uso de **IKEv1 Aggressive Mode** y algoritmos de cifrado simétrico compatibles.

**Phase 1 (CLI):**
```fortinet
config vpn ipsec phase1-interface
    edit "VPN_CLIENT_2295"
        set type dynamic
        set interface "port1"
        set ike-version 1
        set mode aggressive
        set proposal des-sha256
        set dhgrp 14
        set psksecret clave123
        set authusrgrp "VPN_Users_ITLA"
    next
end
```
# Evidencias de Configuración
 
A. Panel de Interfaces


<img width="770" height="260" alt="image" src="https://github.com/user-attachments/assets/f8624818-7cb7-4108-9f0c-cc8fa5fdbee0" />

Explicación: Aquí se visualiza la configuración de las 4 interfaces, incluyendo la WAN conectada al ISP simulado y las dos redes LAN segmentadas.

B. Fase 1 de la VPN

<img width="445" height="337" alt="image" src="https://github.com/user-attachments/assets/5843c7f8-88f7-4c48-ab02-4119004b996f" />

y Fase 2 de la VPN

<img width="412" height="466" alt="image" src="https://github.com/user-attachments/assets/c808e413-2830-49ab-8c2e-1aef00c707d8" />


Explicación: Configuración del túnel en modo Aggressive con el algoritmo DES-SHA256 para garantizar compatibilidad con el entorno de pruebas.

C. Políticas de Seguridad


<img width="1012" height="504" alt="image" src="https://github.com/user-attachments/assets/3e7acca2-3cfc-4fb3-80d9-44bb05a9fc32" />

Explicación: Regla que permite el acceso desde el túnel VPN hacia el Port 2 y Port 3 (LANs).

#Pruebas de Conectividad (Verificación)
Conexión Exitosa en FortiClient
El cliente Windows 10 establece el túnel exitosamente y recibe la dirección IP virtual 10.22.200.1.

<img width="882" height="703" alt="image" src="https://github.com/user-attachments/assets/a6137753-b2ed-487b-84d4-918590655325" />

#Diagnóstico de Ruta (Trace-Route)
Se realizó un tracert desde la Windows VM hacia la PC1 interna (10.22.95.130).
<img width="541" height="183" alt="image" src="https://github.com/user-attachments/assets/56bbc1e3-047f-4ce6-af03-d11877834c89" />
