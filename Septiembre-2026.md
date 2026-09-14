# 💊 Actualización de Septiembre: Pastillero Inteligente Multiusuario (Arquitectura Matricial)

## 📖 1. Investigación Base y Autenticación del Sistema

* **[[TFG de referencia](https://github.com/RoboticsURJC/tfg-amartinez/tree/main)] - Interfaz base**
  * **Concepto:** Diseño de un pastillero automatizado basado en un microcontrolador ESP32-2432S028 con pantalla táctil TFT resistiva. La interfaz de usuario se desarrolla utilizando la librería LVGL y cuenta con un sistema de autenticación mediante PIN para restringir accesos no autorizados.
  * **Utilidad para el proyecto:** Este documento sirve como núcleo del hardware interactivo. Aprovechando su arquitectura de seguridad mediante PIN y el entorno gráfico con LVGL, se implementará una **interfaz dual**. El objetivo principal es reducir al máximo la complejidad de la pantalla para el usuario final, delegando toda la carga de configuración a un panel de administración protegido.

* **Sistemas de singulación y dispensación a granel en robótica farmacéutica**
  * **Concepto:** Transición de sistemas de dosificación por casillero personal a tolvas centralizadas por tipo de fármaco, utilizando mecanismos rotatorios para aislar y dispensar unidades individuales.
  * **Utilidad para el proyecto:** Justifica el cambio de paradigma hacia una matriz de almacenamiento. El sistema albergará 14 compartimentos asignados por *tipo de medicamento* o dolencia, centralizando el inventario y preparando la medicación de forma dinámica según el perfil del usuario para abarcar más usuarios por dispositivo, siendo más escalable.

* **Interacción Humano-Robot en interfaces de asistencia geriátrica**
  * **Concepto:** Adaptación de interfaces para personas con deterioro cognitivo leve o problemas de visión, minimizando la carga visual y utilizando mensajes directos y respetuosos.
  * **Utilidad para el proyecto:** Define la estrategia para simplificar la interacción. El usuario mayor no tendrá que navegar por ningún menú. Al identificarse, la pantalla actuará puramente como un semáforo visual (pantalla en verde) acompañada de un mensaje auditivo claro y guiado.

* **Sistemas de bucle cerrado en dispositivos IoT de salud**
  * **Concepto:** Uso de sensores para confirmar físicamente acciones en el mundo real, cerrando el ciclo de monitorización.
  * **Utilidad para el proyecto:** Permite validar la adherencia terapéutica. Un sensor de obstáculos confirmará si la medicación ha sido retirada de la bandeja, generando registros de consumo reales y no solo mecánicos.

---

## 🛠️ 2. Metodología: Estrategia de Dosificación Dinámica y Multiusuario

### 2.1. Matriz Centralizada de Fármacos
El diseño abandona los casilleros por persona para adoptar una matriz de **14 depósitos a granel**. 
* Cada compartimento se asigna a un tipo de medicamento o dolencia y cuenta con un mecanismo dispensador individual (ej. disco rotatorio ranurado). 
* La lógica en C++ del ESP32 cruza el identificador NFC del usuario con un diccionario JSON de recetas médicas. Al detectar el tag, el sistema acciona secuencialmente los motores necesarios para preparar la combinación exacta de pastillas requerida para esa persona y hora.

### 2.2. Interfaz Dual: Reducción Extrema de Complejidad
Para garantizar la accesibilidad, el sistema separa completamente la experiencia del cuidador de la del paciente:
* **Modo Administrador (Cuidadores):** Protegido por una contraseña numérica en la pantalla táctil. Permite al personal del centro rellenar los depósitos (aprox. una vez por semana), asignar medicamentos a cada tolva, configurar las recetas por usuario y consultar un registro diario de tomas.
* **Modo Usuario (Pacientes):** Diseñado para reducir a cero la fricción tecnológica. La pantalla permanece en reposo. Cuando el usuario acerca su NFC, el sistema bloquea cualquier menú complejo. La pantalla cambia a un verde brillante y el altavoz emite un mensaje directo: *"Don/Doña [Nombre], le toca su dosis de [mañana/tarde/noche] de la medicación para [dolencia]. Recójala cuando escuche el sonido o vea la pantalla en verde"*.

### 2.3. Trazabilidad con Sensor de Confirmación (Bucle Cerrado)
El registro diario de tomas (accesible desde el Modo Admin) no se basará únicamente en si los motores han girado. 
* Se integrará un **sensor (posiblemente infrarrojo)** en la bandeja de recogida.
* Una vez dispensada la medicación, el código del ESP32 esperará la confirmación del sensor. 
* Solo cuando el sensor detecte que la mano ha retirado las pastillas, el sistema anotará la toma como "Completada". Si transcurre un tiempo límite sin recogida, el sistema generará una alerta y registrará la toma como "Olvidada".