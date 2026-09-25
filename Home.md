Actividad de refuerzo #2.3 — Conectividad en IoT

Integrantes: Victor Luna, Diego Papagayo, Federico Valdez

1. Descripción del proceso

Nuestro Challenge monitorea la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro. Para esta actividad extendimos ese proceso a una red distribuida: varios nodos de monitoreo (nivel/caudal y variables meteorológicas) repartidos en distintos puntos críticos, comunicados mediante MQTT hacia una plataforma IoT en la nube.

2. Diseño de la conectividad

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

(Inserten aquí la captura del diagrama de topología de Packet Tracer.)

3. Dispositivos utilizados en Cisco Packet Tracer

Access Point0: Access Point inalámbrico, SSID "IoT-Agua", punto de acceso de la WLAN de nodos.

Router0: enruta el tráfico entre la WLAN de nodos (192.168.10.0/24) y la LAN de servicios (192.168.20.0/24); representa la salida hacia Internet.

Switch0: switch de la LAN de servicios, conecta el Broker MQTT, la Plataforma IoT y el Dashboard hacia el router.

MCU0, MCU1, MCU2: nodos sensores inalámbricos, representan los puntos críticos de monitoreo (nivel/caudal y variables meteorológicas).

MQTT-BROKER: Single Board Computer (SBC) que actúa como broker MQTT, IP 192.168.20.20, con autenticación de usuario habilitada.

NODO1-MQTT: Single Board Computer (SBC) configurado como cliente MQTT, conectado al broker mediante usuario y contraseña.

IOT-PLATFORM: Server que representa la plataforma IoT en la nube.

DASHBOARD: PC que representa el tablero de consulta del usuario final.

4. Proceso de validación en Cisco Packet Tracer

Armamos la topología completa con los dispositivos descritos arriba, distribuidos en las dos subredes.

Configuramos las direcciones IP de cada dispositivo y verificamos la conectividad entre la WLAN de nodos y la LAN de servicios a través del router.

Configuramos el Broker MQTT con autenticación de usuario, y conectamos NODO1-MQTT como cliente autenticado al broker.

Retos enfrentados y solución:

(Reemplacen esto con lo que realmente les pasó, por ejemplo:)

Al inicio tuvimos un problema de direccionamiento IP entre subredes. Lo resolvimos revisando la configuración del gateway en cada dispositivo.

(Inserten aquí capturas de pantalla de la topología y de la conexión exitosa del cliente al broker.)

5. Referencias


Documentación de Cisco Packet Tracer (IoT y MQTT).
