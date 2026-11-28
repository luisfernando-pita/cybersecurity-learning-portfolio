# Módulo 7: Firewalls y Access Control Lists (ACL)

## 1. Objetivo

Comprender cómo funcionan los firewalls y las listas de control de acceso (ACL), así como aplicar reglas para permitir o bloquear tráfico de red según su protocolo, dirección IP, puerto y dirección de aplicación.

Para esta práctica se utilizó Cisco Packet Tracer con el propósito de configurar una ACL extendida y comprobar su funcionamiento mediante pruebas de conectividad y acceso a servicios.

## 2. Topología de red

Se construyó una topología con los siguientes dispositivos:

- 1 PC-PT (cliente).
- 1 Switch 2960.
- 1 Router Cisco 1941.
- 1 Server-PT (servidor).

![Dispositivos Red](evidence/01-dispositivos-red.png)

### Conexiones

- PC FastEthernet0 ↔ Switch Fa0/1.
- Switch Fa0/2 ↔ Router GigabitEthernet0/0.
- Router GigabitEthernet0/1 ↔ Server FastEthernet0.

## 3. Direccionamiento IP Utilizada

| Dispositivo | Interfaz | Dirección IP | Máscara |
|---|---|---|---|
| PC | FastEthernet0 | 192.168.1.50 | 255.255.255.0 |
| Router | G0/0 | 192.168.1.1 | 255.255.255.0 |
| Router | G0/1 | 192.168.2.1 | 255.255.255.0 |
| Server | FastEthernet0 | 192.168.2.10 | 255.255.255.0 |

**Puertas de enlace:**

- PC: 192.168.1.1
- Server: 192.168.2.1

![Gateways](evidence/02-gateways.png)

Antes de configurar la ACL, se realizaron pruebas de conectividad entre los dispositivos. Los pings fueron exitosos y se comprobó que el cliente podía acceder a los servicios HTTP y HTTPS del servidor.

## 4. Conceptos aplicados

### Firewall

Un firewall controla el tráfico de red mediante reglas que determinan qué comunicaciones pueden permitirse o bloquearse.

Puede utilizar criterios como:

- Dirección IP de origen.
- Dirección IP de destino.
- Protocolo (TCP, UDP, ICMP, entre otros).
- Puerto de origen o destino.
- Dirección del tráfico.

### ACL (Access Control List)

Una ACL es una lista de reglas que permite filtrar tráfico de red.

En esta práctica se utilizó una ACL extendida, que permite especificar direcciones IP de origen y destino, protocolos y puertos.

Las reglas se procesan en orden: se aplica la primera regla que coincide con el paquete.

### Dirección IN y OUT

La dirección se interpreta desde la perspectiva de la interfaz del router:

- **IN:** tráfico que entra al router por esa interfaz.
- **OUT:** tráfico que sale del router por esa interfaz.

Por lo tanto, aplicar una ACL en `GigabitEthernet0/0 IN` significa inspeccionar los paquetes cuando ingresan al router desde la red del cliente.

## 5. Configuración de la ACL

Se configuró una ACL extendida numerada con el identificador 100.


![ACL](evidence/03-access-list.png)



### Interpretación de las reglas

| Regla | Acción | Descripción |
|---|---|---|
| 10 | PERMIT | Permite TCP desde 192.168.1.0/24 hacia el servidor por el puerto 80 (HTTP). |
| 20 | PERMIT | Permite TCP desde 192.168.1.0/24 hacia el servidor por el puerto 443 (HTTPS). |
| 30 | DENY | Bloquea TCP desde 192.168.1.0/24 hacia el servidor por el puerto 22 (SSH). |
| 40 | DENY | Bloquea cualquier otro paquete IPv4 que no haya coincidido con las reglas anteriores. |

**Nota sobre la máscara wildcard:**

La máscara `0.0.0.255` identifica la red `192.168.1.0/24` en esta ACL.

**Nota sobre el alcance de la regla 40:**

La regla `deny ip any any` es una regla general. Bloquea todo el tráfico IPv4 restante que atraviese esta ACL, independientemente de su dirección IP de origen o destino. No se limita exclusivamente al servidor `192.168.2.10`.

En una política que busque restringir únicamente el acceso del cliente al servidor, podría utilizarse una regla más específica:

```cisco
access-list 100 deny ip 192.168.1.0 0.0.0.255 host 192.168.2.10
```

Esta alternativa es una observación de diseño; la configuración utilizada durante la práctica fue `deny ip any any`.

## 6. Pruebas realizadas

Después de aplicar la ACL, se realizaron las siguientes pruebas desde el cliente:

### Prueba 1: HTTP

Se accedió desde el navegador del PC a:

![HTTP](evidence/04-http.png)

**Resultado:** acceso permitido. La página del servidor se mostró correctamente.

### Prueba 2: HTTPS

Se accedió desde el navegador del PC a:

![HTTPS](evidence/05-https.png)

**Resultado:** acceso permitido. La página del servidor se mostró correctamente.

### Prueba 3: SSH

Se intentó establecer una conexión SSH mediante:

![SSH](evidence/06-ssh.png)

**Resultado:** la conexión terminó por tiempo de espera (`connection time out; remote host not responding`).

La regla número 30 estaba configurada para bloquear el tráfico TCP destinado al puerto 22. El incremento de su contador de coincidencias permitió confirmar que los paquetes coincidieron con dicha regla de denegación.

## 7. Verificación de la ACL

Se utilizó el siguiente comando en el router:

```cisco
show access-lists
```

Resultado observado:

![MATCHES](evidence/07-coincidencias.png)

### Interpretación de los contadores

- **Regla 10:** registró 5 coincidencias con tráfico HTTP.
- **Regla 20:** registró 6 coincidencias con tráfico HTTPS.
- **Regla 30:** registró 12 coincidencias con paquetes TCP destinados al puerto 22 que coincidieron con la regla de bloqueo.
- **Regla 40:** registró 8 coincidencias con otros paquetes IPv4 que no coincidieron con las reglas anteriores.

Los contadores representan paquetes que coincidieron con cada regla, no necesariamente sesiones o conexiones completas.


## 8. Conclusiones

Durante este módulo aprendí a configurar y verificar una ACL extendida en un router Cisco utilizando Packet Tracer.

La práctica permitió comprobar que:

- Es posible permitir el acceso a servicios específicos mediante puertos TCP.
- Una ACL puede bloquear comunicaciones hacia determinados servicios.
- Las reglas se procesan en orden y la primera coincidencia determina la acción.
- La dirección `IN` o `OUT` depende de la interfaz del router.
- Los contadores de coincidencias permiten verificar qué reglas están procesando paquetes.

También comprendí la importancia de revisar el alcance de las reglas generales, como `deny ip any any`, para evitar bloquear comunicaciones que no se pretendía restringir.

Estos conocimientos son relevantes para tareas de administración de redes, control de acceso y análisis de tráfico dentro de un entorno de ciberseguridad.

## 10. Herramientas utilizadas

- Cisco Packet Tracer 9.0.0.
- Router Cisco 1941.
- Switch Cisco 2960.
- PC-PT y Server-PT.

---

