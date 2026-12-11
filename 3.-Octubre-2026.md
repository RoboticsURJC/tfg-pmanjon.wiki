ANTECEDENTES:
Martes 29 de septiembre 
Concerté una reunión con 2 trabajadoras sociales de la Concejalía de Bienestar Social, Sanidad, Consumo y Mascotas, que llevan el Programa de promoción de la autonomía y prevención de la dependencia de Fuenlabrada. En esta reunión les conté sobre mi idea del TFG y como me gustaría contar con su ayuda para hacerlo más realista, útil y práctico, al final son el cliente final a los que quiero ayudar, el público objetivo. También les comenté sobre probar el prototipo final en alguno de sus centros como parte de esta investigación y colaboraciones futuras. Me comunicaron sus inquietudes, las ganas que tenían de ayudarme, de que les parecía muy bien cualquier proyecto e idea que ayudase a la autonomía y facilidad para las personas mayores. Esta reunión desencadenó en una posterior reunión con un Centro de Día y una Residencia para que pudiese hablar con las enfermeras y analizase sus necesidades

ACTUALIDAD:
Martes 6 de octubre
Me reuní primero con el Centro de día, les comenté mi idea y mi propuesta, están muy abiertos a ayudarme si elijo que mi prototipo se adapte a sus necesidades, ya que lo que primero me enseñaron es que *las necesidades de un centro de día son muy distintas a las necesidades de una residencia*, principalmente en medicación.
CENTRO DE DÍA
Necesidades: Dosificación por mesa: mesas de 5 personas variables, manipulación mínima, que los sobrantes se devuelvan íntegros a la familia, unas 30 personas.
Diferencias: Pastillero semanal dosificado por la familia o la farmacia, manipulación de la medicación mínima, excedente de medicación, días semanales variables, la semana son 5 días, de lunes a viernes, son 3 tomas: Desayuno, 12:30 y Comida.
Similitudes: Los lunes les llega al medicación semanal
Inquietudes/problemas: privacidad y datos; alarma molesta; movimiento de usuarios entre mesas; precio; sobrantes semanales; mínima manipulación.
Ideas/soluciones: bbdd interna, no queremos datos de pacientes, se manejan en local; no tiene alarma, solo avisa por notificación al ordenador si hay alguien que no le hayamos suministrado la toma en esa franja 5-10 minutos antes de la finalización del horario de toma para que tengan margen de suministrarlo en hora; gestionable desde al interfaz del pastillero además de colocando/quitando el/los pastilleros incorrectos; intentamos que sea lo más asequible posible; se entregan al final de semana agrupados a la familia junto con un informe de día al que pertenecen y posible por qué; se cogerá un tamaño estándar de blister lineal que trataremos con el centro para que se introduzca íntegro en nuestro dispositivo semanalmente y solo suministre el que debe en cada momento.

RESIDENCIA
Necesidades: Dosificación por mesa: mesas de 3-4 personas variables, unas 60 personas, una enfermera.
Diferencias: Pastillero semanal dosificado por la farmacia, manipulación de la medicación mínima, la semana son 7 días, de lunes a domingo, son 4 tomas: Desayuno, Comida, Cena y Noche.
Inquietudes/problemas: privacidad y datos; movimiento de usuarios entre mesas; triturar pastillas, tamaño; dispensación
Ideas/soluciones: bbdd interna, no queremos datos de pacientes, se manejan en local; movimiento de usuarios entre mesas; gestionable desde al interfaz del pastillero además de colocando/quitando el/los pastilleros incorrectos; se usaba un método rudimentario, si pudiésemos añadir un método por pastillero que se pueda colocar pequeñas fundas de nitrilo entre las prensas que es hipoalergénico para evitar al trazabilidad entre trituración de pastilla y pastilla, pero facilitando esa funcionalidad; compacto, pensé en algo como el cambio de discos de los maleteros de los coches antiguos; un pistón que empuja el compartimento.
*Nos dejaron un blister vacío circular para investigar*

# 📊 Análisis Comparativo y Requerimientos de Producto

**Fecha de reunión:** Martes, 6 de octubre  
**Contexto:** Reunión preliminar para definir las necesidades del prototipo según el tipo de instalación (Centro de Día vs. Residencia).

---

## 🔍 Conclusión Principal
Las necesidades operativas y de dispensación de medicación entre un **Centro de Día** y una **Residencia** presentan diferencias sustanciales que afectan directamente al diseño del dispositivo.

---

## ⚖️ Tabla Comparativa de Requerimientos

| Criterio | 🏥 Centro de Día | 🏡 Residencia |
| :--- | :--- | :--- |
| **Capacidad / Usuarios** | ~30 personas | ~60 personas (1 enfermera a cargo) |
| **Distribución de Mesas** | Mesas de 5 personas (dinámicas) | Mesas de 3-4 personas (dinámicas) |
| **Días Operativos** | 5 días / semana (Lunes a Viernes) | 7 días / semana (Lunes a Domingo) |
| **Tomas Diarias** | **3 tomas:** Desayuno, 12:30, Comida | **4 tomas:** Desayuno, Comida, Cena, Noche |
| **Origen del Pastillero** | Dosificado por la familia o farmacia | Dosificado por la farmacia |
| **Gestión de Sobrantes** | Devolución íntegra a las familias al final de semana | Gestión interna continua |
| **Recepción de Medicación**| Los lunes llega la medicación semanal | Flujo continuo semanal/diario |
| **Desafíos Específicos** | • Evitar alarmas molestas<br>• Precio asequible<br>• Control de sobrantes semanales | • Reducción del tamaño del dispositivo<br>• Necesidad de triturar pastillas<br>• Mecanismo rápido de dispensación |

---

## 💡 Inquietudes y Soluciones Propuestas

### 🛡️ Propuestas Transversales (Comunes a Ambos Centros)
* **Privacidad y Protección de Datos:** 
  * BBDD en local dentro del dispositivo.
  * No se almacenan datos personales sensibles de pacientes.
* **Movilidad entre Mesas:**
  * Reasignación ágil de usuarios desde la propia interfaz interactiva del pastillero.
  * Gestión física al colocar o retirar pastilleros detectados como incorrectos.

---

### 🏥 Soluciones para Centro de Día
* **Notificaciones Silenciosas:** Sin alarmas sonoras molestas. Alerta visual en ordenador 5–10 minutos antes de terminar la franja horaria para asegurar la toma a tiempo.
* **Gestión de Sobrantes:** Agrupación de excedentes al final de semana para entrega a familias, acompañados de un informe de incidencias por día y motivo.
* **Integración del Blíster:** Uso de blíster lineal de tamaño estándar provisto por el centro, insertado íntegramente en el dispositivo para garantizar manipulación mínima.
* **Asequibilidad:** Enfoque de producción de bajo coste para facilitar la adopción por parte de las familias.

---

### 🏡 Soluciones para Residencia
* **Mecanismo de Dispensación:** Diseño compacto inspirado en el cambiador de CD lineal/carrusel de maleteros antiguos, accionado por un pistón que empuja el compartimento.
* **Módulo de Triturado Seguro:** Sistema de triturado que integra fundas desechables de nitrilo hipoalergénico entre prensas, evitando la contaminación cruzada entre pacientes.

---

📌 **Material de prueba disponible:** Blíster circular vacío (entregado para investigación de volumen y mecanismo).