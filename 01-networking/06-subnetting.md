# Módulo 6 — Subnetting

## 1. Introducción

El subnetting es una técnica utilizada para dividir una red IP en subredes más pequeñas.

Permite organizar dispositivos, administrar direcciones IP, mejorar la segmentación de una red y controlar la comunicación entre diferentes segmentos.

En ciberseguridad, comprender subnetting es importante para analizar tráfico de red, identificar dispositivos, interpretar reglas de firewall y detectar comunicaciones entre diferentes subredes.

## 2. Conceptos fundamentales

### Dirección IPv4

Una dirección IPv4 tiene 32 bits, divididos en cuatro octetos de 8 bits.

Ejemplo:

`192.168.1.100`

Cada octeto puede representar un valor entre 0 y 255.

### Máscara de subred

La máscara de subred permite identificar qué parte de una dirección IP corresponde a la red y qué parte corresponde a los hosts.

Ejemplo:

| Prefijo CIDR | Máscara decimal |
|---|---|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |

### Prefijo CIDR

El prefijo CIDR indica cuántos bits se utilizan para identificar la red.

Por ejemplo:

`192.168.1.50/26`

Esto significa que:
- 26 bits identifican la red.
- 6 bits quedan disponibles para hosts.
- IPv4 tiene 32 bits en total.

## 3. Fórmulas importantes

### Bits disponibles para hosts

`Bits para hosts = 32 - prefijo CIDR`

Ejemplo:

`32 - 26 = 6 bits`

### Cantidad de direcciones IP totales

`2^h`

Donde `h` representa los bits disponibles para hosts.

### Cantidad de hosts utilizables

`2^h - 2`

Se restan dos direcciones:
- Dirección de red.
- Dirección de broadcast.

Esta fórmula corresponde a las subredes IPv4 convencionales; existen excepciones como `/31` y `/32`.

### Tamaño del bloque

Cuando el cambio de máscara ocurre en un octeto, se calcula:

`256 - valor del octeto de la máscara`

Ejemplo para `/26`:

`256 - 192 = 64`

Por lo tanto, cada bloque contiene 64 direcciones IP.

## 4. Procedimiento para resolver subnetting

Para identificar la información de una subred, podemos seguir estos pasos:

1. Identificar el prefijo CIDR.
2. Obtener la máscara decimal correspondiente.
3. Calcular los bits disponibles para hosts.
4. Calcular el tamaño del bloque, cuando corresponda.
5. Identificar el bloque al que pertenece la dirección IP.
6. Determinar la dirección de red.
7. Determinar la dirección de broadcast.
8. Obtener el rango de hosts utilizables.
9. Calcular la cantidad de hosts disponibles.

## 5. Ejercicios prácticos realizados

### Ejercicio 1: 192.168.1.50/26

**Datos obtenidos:**

| Elemento | Resultado |
|---|---|
| Dirección IP | 192.168.1.50/26 |
| Máscara | 255.255.255.192 |
| Tamaño del bloque | 64 |
| Dirección de red | 192.168.1.0 |
| Broadcast | 192.168.1.63 |
| Primer host | 192.168.1.1 |
| Último host | 192.168.1.62 |
| Hosts utilizables | 62 |

El número 50 pertenece al bloque de 0 a 63.

### Ejercicio 2: 192.168.1.150/26

| Elemento | Resultado |
|---|---|
| Dirección IP | 192.168.1.150/26 |
| Máscara | 255.255.255.192 |
| Tamaño del bloque | 64 |
| Dirección de red | 192.168.1.128 |
| Broadcast | 192.168.1.191 |
| Primer host | 192.168.1.129 |
| Último host | 192.168.1.190 |
| Hosts utilizables | 62 |

El número 150 pertenece al bloque de 128 a 191.

### Ejercicio 3: 192.168.1.70/27

| Elemento | Resultado |
|---|---|
| Dirección IP | 192.168.1.70/27 |
| Máscara | 255.255.255.224 |
| Tamaño del bloque | 32 |
| Dirección de red | 192.168.1.64 |
| Broadcast | 192.168.1.95 |
| Primer host | 192.168.1.65 |
| Último host | 192.168.1.94 |
| Hosts utilizables | 30 |

El número 70 pertenece al bloque de 64 a 95.

### Ejercicio 4: 192.168.1.200/27

| Elemento | Resultado |
|---|---|
| Dirección IP | 192.168.1.200/27 |
| Máscara | 255.255.255.224 |
| Tamaño del bloque | 32 |
| Dirección de red | 192.168.1.192 |
| Broadcast | 192.168.1.223 |
| Primer host | 192.168.1.193 |
| Último host | 192.168.1.222 |
| Hosts utilizables | 30 |

El número 200 pertenece al bloque de 192 a 223.

### Ejercicio 5: 10.25.30.40/8

| Elemento | Resultado |
|---|---|
| Dirección IP | 10.25.30.40/8 |
| Máscara | 255.0.0.0 |
| Bits para hosts | 24 |
| Dirección de red | 10.0.0.0 |
| Broadcast | 10.255.255.255 |
| Primer host | 10.0.0.1 |
| Último host | 10.255.255.254 |
| Hosts utilizables | 16,777,214 |

Con `/8`, solamente el primer octeto identifica la red.

### Ejercicio 6: 172.16.0.0/16

| Elemento | Resultado |
|---|---|
| Dirección de red | 172.16.0.0 |
| Máscara | 255.255.0.0 |
| Bits para hosts | 16 |
| Broadcast | 172.16.255.255 |
| Primer host | 172.16.0.1 |
| Último host | 172.16.255.254 |
| Hosts utilizables | 65,534 |

Con `/16`, los primeros dos octetos identifican la red.

## 6. Identificación de dispositivos dentro de una misma subred

Para determinar si dos dispositivos pertenecen a la misma subred, debemos aplicar la máscara correspondiente a cada dirección IP y comparar sus direcciones de red.

### Ejemplo 1: dispositivos en la misma subred

- Equipo A: `172.16.10.20/16`
- Equipo B: `172.16.200.50/16`

Ambos tienen la misma dirección de red:

`172.16.0.0`

Por lo tanto, pertenecen a la misma subred.

### Ejemplo 2: dispositivos en subredes diferentes

- Equipo A: `172.16.10.20/16`
- Equipo B: `172.17.10.20/16`

Sus direcciones de red son:

- Equipo A: `172.16.0.0`
- Equipo B: `172.17.0.0`

Por lo tanto, pertenecen a subredes diferentes.

### Ejemplo 3: comparación con /24

- Equipo A: `192.168.1.20/24`
- Equipo B: `192.168.2.20/24`

Sus direcciones de red son:

- Equipo A: `192.168.1.0`
- Equipo B: `192.168.2.0`

Por lo tanto, pertenecen a subredes diferentes.

## 7. Comparación entre prefijos CIDR

| Característica | /8 | /16 | /24 | /26 | /27 |
|---|---:|---:|---:|---:|---:|
| Máscara | 255.0.0.0 | 255.255.0.0 | 255.255.255.0 | 255.255.255.192 | 255.255.255.224 |
| Bits para hosts | 24 | 16 | 8 | 6 | 5 |
| Direcciones totales | 16,777,216 | 65,536 | 256 | 64 | 32 |
| Hosts utilizables | 16,777,214 | 65,534 | 254 | 62 | 30 |

**Conclusión:** cuanto mayor es el prefijo CIDR, más bits se utilizan para identificar la red y menos direcciones quedan disponibles para hosts.

## 8. Importancia del subnetting en ciberseguridad

El subnetting es una habilidad importante para diferentes actividades de ciberseguridad:

- **Análisis de tráfico:** identificar si dos dispositivos pertenecen a la misma red.
- **Administración de redes:** comprender cómo se distribuyen las direcciones IP.
- **Firewalls:** interpretar reglas que utilizan rangos y segmentos de red.
- **SOC:** investigar comunicaciones entre dispositivos de diferentes subredes.
- **Segmentación de redes:** separar equipos y servicios para limitar comunicaciones innecesarias.
- **Análisis de incidentes:** identificar el segmento de red al que pertenece un dispositivo sospechoso.

## 9. Evaluación final

Se realizó una evaluación de cinco preguntas utilizando la dirección `192.168.1.180/26` y ejercicios de identificación de subredes.

**Resultado obtenido: 5/5 respuestas correctas (100%).**

Se demostraron los siguientes conocimientos:

- Conversión de prefijos CIDR a máscaras decimales.
- Identificación de direcciones de red.
- Identificación de direcciones de broadcast.
- Cálculo del rango de hosts disponibles.
- Determinación de la cantidad de hosts utilizables.
- Identificación de dispositivos que pertenecen a la misma subred.

## 10. Conclusión

Durante este módulo aprendí a calcular e interpretar subredes IPv4 utilizando diferentes prefijos CIDR.

También comprendí cómo identificar direcciones de red, broadcast, rangos de hosts y cantidades de direcciones disponibles.

Finalmente, practiqué cómo determinar si dos dispositivos pertenecen a la misma subred, una habilidad que será útil para analizar tráfico de red, comprender reglas de firewall y trabajar en entornos de ciberseguridad.

**Estado del módulo:** Teoría, ejercicios prácticos y evaluación final completados.
