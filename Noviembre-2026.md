ANTECEDENTES:
Martes 6 de octubre
Tras las reuniones con el Centro de Día y la Residencia quedó abierta una decisión importante: adaptar el prototipo a uno de los dos centros o buscar una solución que sirviera para ambos. Además, la Residencia nos dejó un blíster circular vacío para investigar, y el Centro de Día trabaja con un pastillero rectangular semanal.

ACTUALIDAD:
Martes 17 de noviembre
Se me pidió elaborar un **documento técnico** con la idea, un prototipo conceptual, los inconvenientes y los siguientes pasos, maquetado en la plantilla LaTeX de TFG/TFM de la URJC. Al analizar los dos pastilleros me di cuenta de que **son la misma matriz de 7 días × 4 tomas (28 celdas)**: lo único que cambia es la geometría. Por eso he decidido **no elegir un centro, sino diseñar un único mecanismo con una base común y dos variantes**, una circular para la Residencia y otra rectangular para el Centro de Día.

📄 **Documento técnico (PDF):** [documento_tecnico_TFG.pdf](https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Docs/documento-tecnico/documento_tecnico_TFG.pdf)
📁 **Código fuente LaTeX:** [Docs/documento-tecnico/latex.zip](https://github.com/RoboticsURJC/tfg-pmanjon/tree/main/Docs/documento-tecnico/latex)

---

# 🧩 Idea principal: misma lógica, distinta geometría

| | 🏡 Residencia | 🏥 Centro de Día |
| :--- | :--- | :--- |
| **Pastillero** | Blíster circular de 28 celdas | Blíster rectangular SPD 7 × 4 |
| **Variante del dispositivo** | **R (rotativa)** | **C (cartesiana)** |
| **Cómo se llega a una celda** | 1 eje: giro θ | 2 ejes: X (día) e Y (toma) |
| **Tomas activas** | 4, todos los días | 3, de lunes a viernes |

El software siempre trabaja con la celda lógica *(día, toma)*; solo cambia la función que la convierte en una posición física (un ángulo o unas coordenadas X-Y).

<p align="center">
  <img src="https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Imgs/pastillero_circular_frontal.jpg?raw=true" width="32%"/>
  <img src="https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Imgs/pastillero_circular_trasera.jpg?raw=true" width="32%"/>
  <img src="https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Imgs/pastillero_spd_cuadrado.jpg?raw=true" width="32%"/>
</p>
<p align="center"><i>Blíster circular de la Residencia (cara de extracción y de alvéolos, con los datos del paciente difuminados) y pastillero rectangular SPD de referencia.</i></p>

---

# ⚙️ Diseño del mecanismo

**Módulos comunes** a las dos variantes:
1. **Cargador de 5 cartuchos apilados** (uno por usuario de la mesa), inspirado en los cargadores de CD de los maleteros de los coches antiguos. Cada cartucho es una bandeja impresa en 3D donde se encaja el blíster de la farmacia tal cual llega, sin reenvasar.
2. **Selección del cartucho (eje Z)** con un ascensor de husillo.
3. **Extracción (eje Y)**: un pistón saca el cartucho a la zona de dispensado y lo devuelve después.
4. **Punzón**: presiona el alvéolo hasta romper la lámina y la pastilla cae por gravedad.
5. **Conducto con barrera IR** para confirmar que la dosis ha caído.
6. **Distribuidor de 5 vasos** (uno por usuario), para que **nunca se mezcle la medicación de dos personas**.

**Módulo específico**: el posicionado. En la variante R es una plataforma giratoria; en la variante C es un carro en X, y la fila la fija el propio eje Y.

**Cambios respecto a octubre:**
- ❌ **Sin NFC en los cartuchos**: los usuarios no interactúan con el pastillero, así que **solo hay un menú de administrador** (con PIN). El administrador asigna cada ranura a un código de usuario, y un microinterruptor en cada ranura detecta si se saca un cartucho y la bloquea hasta que se confirme de nuevo.
- ✅ **Etiqueta NFC externa (y código QR)** para consultar o descargar las **instrucciones de uso** con el móvil.
- ✅ **Triturador/cortador externo** (lo pidió la Residencia): manual, acoplado al lateral y fuera del recorrido de la pastilla. Para que **no queden trazas** de una medicación a otra, la pastilla **nunca toca una pieza reutilizable**: se tritura dentro de un sobre o funda desechable entre caras de acero inoxidable, y para cortar se usan cuchillas desechables o una por usuario. La decisión de triturar o partir la toma siempre el médico o el farmacéutico (no todas las pastillas se pueden manipular).

---

# 🔒 Protección de datos y comunicación

- La **base de datos es del centro**: está en sus equipos, **sin conexión a Internet**, y la gestionan ellos desde el menú de administrador.
- **Yo no tengo acceso a los datos** ni lo necesito; para las pruebas usaré datos ficticios.
- La comunicación es **interna por MQTT**, con un servidor Mosquitto en la red del centro, cifrado TLS, una contraseña por dispositivo y permisos (ACL) por mesa.
- **Avisos diarios** y un **informe semanal por usuario** con la medicación que falta por tomarse, la que no se tomó y la que se necesitó de más. Todo se queda en el centro.

---

# 📚 Referencia principal: MyMeds

El TFG se basa en [MyMeds (tfg-amartinez)](https://github.com/RoboticsURJC/tfg-amartinez), un pastillero automático **individual** para el entorno doméstico. Partir de él descarta directamente dos ideas:
- **Un dispositivo individual por usuario** → mi diseño atiende a una mesa de hasta 5 usuarios (es una de las líneas futuras de MyMeds: el soporte multiusuario).
- **Un brazo robótico** → caro, voluminoso y poco fiable con pastillas pequeñas.

El resto del diseño (base común con dos variantes, cargador de cartuchos, punzón, triturador, servidor del centro y MQTT) es propio.

---

# 💶 Presupuesto orientativo

Aproximadamente **191 € por dispositivo** (primer prototipo), con los precios consultados el 17/11/2026 y citados en la bibliografía del documento. Los consumibles del triturador no están incluidos.

---

# ⚠️ Inconvenientes y riesgos principales

- Fuerza necesaria para romper la lámina del blíster (**por medir**).
- Tolerancias del blíster circular y alineación de las celdas.
- Detección fiable de pastillas pequeñas con la barrera IR.
- Tamaño del dispositivo con 5 cartuchos apilados en mesas pequeñas.
- Rapidez de dispensación para una mesa completa.
- Contaminación cruzada al triturar o cortar (resuelta con consumibles desechables).

---

# 📝 Pendientes

- [ ] Medir el blíster circular: diámetro, paso angular (tiene una muesca, así que no son 360°/28) y fuerza de rotura.
- [ ] Acordar con el Centro de Día el formato del SPD rectangular y qué fila corresponde a cada una de sus 3 tomas.
- [ ] Definir con los centros las dimensiones máximas del dispositivo.
- [ ] Decidir con el tutor: empezar por la variante R (ya tengo el blíster real), distribuidor de 5 vasos o vaso único, y si el triturado y el corte entran en el primer prototipo.