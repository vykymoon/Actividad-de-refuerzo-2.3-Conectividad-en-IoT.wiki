Actividad de refuerzo #2.3 — Conectividad en IoT

Integrantes: Victor Luna, Diego Papagayo, Federico Valdez

1. Descripción del proceso

Nuestro Challenge monitorea la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro. Para esta actividad extendimos ese proceso a una red distribuida: varios nodos de monitoreo (nivel/caudal y variables meteorológicas) repartidos en distintos puntos críticos, comunicados mediante MQTT hacia una plataforma IoT en la nube.

2. Diseño de la conectividad
<img width="882" height="621" alt="image" src="https://github.com/user-attachments/assets/9602490d-95ae-4319-a1db-ab1d2f4ef1c8" />

Tipo de red:

WLAN "IoT-Agua" (192.168.10.0/24): agrupa los nodos de monitoreo hídrico de forma inalámbrica.

LAN de servicios (192.168.20.0/24): aloja el Broker MQTT, la Plataforma IoT y el Dashboard.

Un router interconecta ambas subredes y representa la salida hacia Internet, donde en un despliegue real estaría alojada la plataforma en la nube.

Protocolo MQTT:

Se eligió MQTT por ser un protocolo publicador/suscriptor liviano, de bajo consumo de ancho de banda, ideal para sensores con recursos limitados. Roles definidos:

Publicadores: nodos de monitoreo.

Broker: MQTT-BROKER, autentica clientes y enruta mensajes.

Suscriptores: Plataforma IoT y Dashboard.

Convención de tópicos propuesta (por punto de monitoreo y variable):

sabana/punto/nivel
sabana/punto/caudal
sabana/punto/temperatura
sabana/punto/humedad
sabana/punto/lluvia

Ejemplo: sabana/puntoA/nivel, sabana/puntoA/caudal

Ecosistema IoT completo:

Dispositivos (nodos sensores) → Gateway/Access Point → Router → Broker MQTT → Plataforma IoT (suscriptor) → Dashboard (usuario final, HTTP)

3. Dispositivos utilizados en Cisco Packet Tracer

Access Point0: Access Point inalámbrico, SSID "IoT-Agua", punto de acceso de la WLAN de nodos.

Router0: enruta el tráfico entre la WLAN de nodos (192.168.10.0/24) y la LAN de servicios (192.168.20.0/24); representa la salida hacia Internet.

Switch0: switch de la LAN de servicios, conecta el Broker MQTT, la Plataforma IoT, su cliente MQTT y el Dashboard hacia el router.

MCU0, MCU1, MCU2: nodos sensores inalámbricos, representan los puntos críticos de monitoreo (nivel/caudal y variables meteorológicas).

MQTT-BROKER: Single Board Computer (SBC) que actúa como broker MQTT, IP 192.168.20.20, con autenticación de usuario habilitada.

NODO1-MQTT: Single Board Computer (SBC) configurado como cliente MQTT publicador, conectado al broker mediante usuario y contraseña.

IOT-PLATFORM: Server que representa la plataforma IoT en la nube.

IOT-PLATFORM-CLIENT: Single Board Computer (SBC), IP 192.168.20.31, configurado como cliente MQTT de la plataforma; se conecta al broker y se suscribe a los tópicos de monitoreo.

DASHBOARD: PC que representa el tablero de consulta del usuario final.

4. Proceso de validación en Cisco Packet Tracer

Armamos la topología completa con los dispositivos descritos arriba, distribuidos en las dos subredes: la WLAN de nodos (192.168.10.0/24) y la LAN de servicios (192.168.20.0/24).

Configuramos las direcciones IP de cada dispositivo y verificamos la conectividad entre subredes con ping desde IOT-PLATFORM-CLIENT hacia el broker (192.168.20.20), confirmando 4 de 4 paquetes recibidos sin pérdida.

<img width="502" height="411" alt="image" src="https://github.com/user-attachments/assets/d1a2151c-cf3a-482c-8bf0-d37d83e8a61b" />

Configuramos el Broker MQTT con autenticación de usuario (diegogopa), y conectamos NODO1-MQTT y IOT-PLATFORM-CLIENT como clientes autenticados al broker.

<img width="1820" height="677" alt="image" src="https://github.com/user-attachments/assets/77f5ed1a-efd4-438e-90dc-0e6096de5bc8" />

Publicamos un mensaje de prueba desde NODO1-MQTT en el tópico sabana/puntoA/nivel con el valor 75, y confirmamos su recepción exitosa en IOT-PLATFORM-CLIENT, validando el flujo MQTT completo: nodo publicador → broker → plataforma suscriptora.

<img width="607" height="430" alt="image" src="https://github.com/user-attachments/assets/f5962a68-7ed6-4d98-8695-a464cf93606b" /> <img width="1830" height="641" alt="Screenshot 2026-09-25 205057" src="https://github.com/user-attachments/assets/11573116-e475-4cd6-9422-c86c4b3e1e82" />

Retos enfrentados y solución:



 al crear el dispositivo para el cliente de la plataforma a partir de un SBC existente, este heredó una interfaz inalámbrica activa que lo conectaba también a la WLAN de nodos de forma no intencional. Lo corregimos desactivando esa interfaz en su configuración, dejando únicamente la conexión cableada hacia la LAN de servicios.

5. Referencias

Documentación de Cisco Packet Tracer (IoT y MQTT).