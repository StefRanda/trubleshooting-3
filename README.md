# Resolución de Bucle de Enrutamiento: OSPF y VLSM 🌐

### Descripción del Proyecto
Este laboratorio se enfoca en la resolución de problemas de conectividad en un entorno OSPF multi-router. El desafío principal consistió en corregir errores de segmentación de red (VLSM) y fallas en la propagación de rutas debido a configuraciones de Wildcards demasiado restrictivas.

### Problemas Identificados
* **Descalce de Subred (Subnet Mismatch):** El host PC1 estaba en una subred lógica diferente a la de su Gateway (puerta de enlace), a pesar de estar físicamente en el mismo dominio de difusión.
* **Bucles de Enrutamiento:** El comando `tracert` reveló que los paquetes "rebotaban" en los routers debido a la falta de rutas específicas en las tablas de enrutamiento.
* **Configuración de OSPF:** El uso de wildcards `0.0.0.0` impedía que los routers vecinos aprendieran las redes completas, limitando la comunicación solo a las IPs de las interfaces.

### Soluciones Implementadas
1.  **Corrección de VLSM:** Se rediseñó el direccionamiento para el segmento `172.20.2.128/25`. Se reconfiguró el Gateway en R3 a la IP `.130` y se actualizaron la máscara y el gateway en la PC1.
2.  **Optimización de OSPF:** Se actualizaron las sentencias `network` en R1, R2 y R3 utilizando las **Wildcards** correctas (`0.0.0.3`, `0.0.0.127`, `0.0.0.255`) para asegurar la convergencia total de la red.
3.  **Verificación Final:** Se validó la conectividad extremo a extremo mediante `tracert` bidireccional y análisis de la tabla de rutas (`show ip route`).

### Tecnologías Utilizadas
* **Simulador:** Cisco Packet Tracer
* **Protocolos:** OSPFv2
* **Direccionamiento:** IPv4 con VLSM
* **CLI:** Cisco IOS
