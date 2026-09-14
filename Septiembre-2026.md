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

## 💰 3. Análisis de Viabilidad Económica (Presupuesto)

El modelo original estableció un límite presupuestario de 50€ para garantizar su accesibilidad, logrando finalmente un coste inferior a 30€ al adquirir los componentes en plataformas económicas[cite: 1]. Para asegurar que esta actualización sigue la misma filosofía de robótica de bajo coste[cite: 1], se ha realizado el siguiente análisis de impacto económico:

### 3.1. Componentes Reaprovechados (Coste Extra = 0€)
El rediseño matricial es altamente eficiente porque hereda y exprime al máximo la arquitectura electrónica del TFG base:
* **Microcontrolador y Pantalla:** Se mantiene el uso del ESP32-2432S028 con la pantalla táctil TFT integrada.
* **Sistema de Avisos:** Se reutiliza el altavoz de 4 ohmios y 3W para emitir los mensajes sonoros.
* **Controlador de Motores:** La placa de circuito impreso (PCB) original incluye un controlador PWM PCA9685. Este componente es vital para el ahorro, ya que soporta hasta 16 canales por defecto, permitiendo controlar los 14 motores de la nueva matriz sin necesidad de comprar drivers o placas de expansión adicionales.

### 3.2. Nuevos Componentes (Incremento Estimado)
Para implementar la matriz de 14 depósitos, la autenticación y el bucle cerrado, se requiere la siguiente inversión adicional (estimación basada en proveedores de bajo coste):
* **13 Servomotores adicionales:** El diseño original utilizaba un único servomotor SG90 para accionar el trinquete. Al pasar a 14 dispensadores independientes, se deben sumar 13 unidades (~1,50€ - 2,00€/ud): **+ 20€ - 26€**.
* **Módulo NFC (ej. RC522) + Tags (Tarjetas/Llaveros):** Hardware necesario para la identificación segura de múltiples usuarios. **+ 3€ - 5€**.
* **Sensor Infrarrojo (IR) genérico:** Para detectar la retirada de la pastilla en la bandeja central. **+ 1€ - 2€**.
* **Material PLA adicional:** La impresión 3D de la matriz de tolvas requerirá más filamento PLA que el carrusel del modelo original. **+ 3€ - 5€**.

### 📊 Conclusión del Presupuesto

* **Coste del modelo original:** ~30€.
* **Incremento estimado por la actualización:** ~27€ - 38€.
* **Coste Total Estimado del Nuevo Modelo:** **~57€ - 68€**.

Aunque el rediseño eleva el precio final ligeramente por encima del límite original de 50€ indicado en la memoria base, **sigue siendo un sistema  asequible** teniendo en cuenta que abarcará hasta N usuarios con dolencias similares. Conseguir un dispensador automatizado multiusuario, con seguridad criptográfica como es el NFC, validación de toma por hardware con el sensor IR y 14 depósitos a granel independientes por menos de 70€, mantiene intacta la filosofía de impacto social y bajo coste del proyecto original.