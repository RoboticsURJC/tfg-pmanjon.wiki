<html>
<body>
<!--StartFragment--><html><head></head><body><p>ANTECEDENTES:
Martes 17 de noviembre
Elaboré un documento técnico con la idea de diseñar un único mecanismo con una base común y dos variantes: una circular para la Residencia y otra rectangular para el Centro de Día, ya que los dos pastilleros son la misma matriz de 7 días × 4 tomas con distinta geometría.</p>
<p>ACTUALIDAD:
Viernes 11 de diciembre
Mi tutor revisó el documento técnico y me hizo dos indicaciones:</p>
<ol>
<li><strong>Hacer las dos variantes no cabe en el tiempo del TFG</strong>, así que tengo que <strong>elegir uno de los dos centros</strong>, comparando las dos opciones con sus pros y contras.</li>
<li>El documento era <strong>demasiado extenso y con estilo de TFG definitivo</strong>. Como todavía no he decidido, tenía que simplificarlo para explicar esta primera versión y poder enviar mis conclusiones a los centros.</li>
</ol>
<p>Además, me recomendó <strong>preguntar a las trabajadoras sociales</strong> qué opción les parece más útil.</p>
<p>📄 <strong>Resumen técnico (PDF):</strong> <a href="https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Docs/resumen-tecnico/resumen_tecnico_TFG.pdf">resumen_tecnico_TFG.pdf</a>
📁 <strong>Código fuente LaTeX:</strong> <a href="https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Docs/resumen-tecnico/resumen_tecnico_latex.zip">resumen_tecnico_latex.zip</a></p>
<hr>
<h1>⚖️ Las dos opciones</h1>

  | 🏡 Opción A: Residencia | 🏥 Opción B: Centro de Día
-- | -- | --
Usuarios | ~60, con una sola enfermera | ~30
Días y tomas | 7 días, 4 tomas | Lunes a viernes, 3 tomas
Pastillero | Circular, mismo modelo y misma farmacia para todos | Rectangular, sin un modelo común
¿Tengo el pastillero real? | Sí | No
Movimiento | Giro (1 eje) | Dos direcciones (2 ejes)
Parecido con MyMeds | Alto (disco giratorio) | Bajo
Depende de terceros | Poco | Acuerdo con familias y farmacias
Tiempo hasta un prototipo | Menor | Mayor


<p>Para la <strong>Residencia</strong> (~60 personas en mesas de 3–4) harían falta <strong>entre 15 y 20 aparatos</strong>, es decir, unos <strong>2.870–3.830 €</strong>, o <strong>2.650–3.530 € sin triturador</strong>. Es el precio de un primer prototipo con piezas sueltas; comprando en cantidad bajaría.</p>
<h3>🔨 ¿Prescindir del triturador?</h3>
<p>Se valora <strong>prescindir del triturador por coste y tiempo</strong>: añade unos 15 € por aparato y un diseño propio que alargaría el TFG. Si se descarta, la Residencia seguiría triturando como ahora y el triturador quedaría como <strong>mejora futura</strong>. La respuesta sobre cuántas pastillas se trituran ayudará a decidir.</p>
<hr>
<h1>📌 Pendientes</h1>
<ul>
<li>[ ] Recibir la respuesta de las trabajadoras sociales y cerrar la elección del centro.</li>
<li>[ ] Medir el pastillero circular: diámetro, separación y forma de los huecos, y fuerza de rotura.</li>
<li>[ ] Probar los dos métodos de extracción (presión y corte) con el pastillero real.</li>
<li>[ ] Decidir si el triturador entra en el prototipo.</li>
<li>[ ] Confirmar cuántas mesas tiene la Residencia, para ajustar el número de aparatos.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>ANTECEDENTES:
Martes 17 de noviembre
Elaboré un documento técnico con la idea de diseñar un único mecanismo con una base común y dos variantes: una circular para la Residencia y otra rectangular para el Centro de Día, ya que los dos pastilleros son la misma matriz de 7 días × 4 tomas con distinta geometría.

ACTUALIDAD:
Viernes 11 de diciembre
Mi tutor revisó el documento técnico y me hizo dos indicaciones:
1. **Hacer las dos variantes no cabe en el tiempo del TFG**, así que tengo que **elegir uno de los dos centros**, comparando las dos opciones con sus pros y contras.
2. El documento era **demasiado extenso y con estilo de TFG definitivo**. Como todavía no he decidido, tenía que simplificarlo para explicar esta primera versión y poder enviar mis conclusiones a los centros.

Además, me recomendó **preguntar a las trabajadoras sociales** qué opción les parece más útil.

📄 **Resumen técnico (PDF):** [[resumen_tecnico_TFG.pdf](https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Docs/resumen-tecnico/resumen_tecnico_TFG.pdf)](https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Docs/resumen-tecnico/resumen_tecnico_TFG.pdf)
📁 **Código fuente LaTeX:** [[resumen_tecnico_latex.zip](https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Docs/resumen-tecnico/resumen_tecnico_latex.zip)](https://github.com/RoboticsURJC/tfg-pmanjon/blob/main/Docs/resumen-tecnico/resumen_tecnico_latex.zip)

---

# ⚖️ Las dos opciones

| | 🏡 Opción A: Residencia | 🏥 Opción B: Centro de Día |
| :--- | :--- | :--- |
| **Usuarios** | ~60, con una sola enfermera | ~30 |
| **Días y tomas** | 7 días, 4 tomas | Lunes a viernes, 3 tomas |
| **Pastillero** | Circular, mismo modelo y misma farmacia para todos | Rectangular, sin un modelo común |
| **¿Tengo el pastillero real?** | Sí | No |
| **Movimiento** | Giro (1 eje) | Dos direcciones (2 ejes) |
| **Parecido con MyMeds** | Alto (disco giratorio) | Bajo |
| **Depende de terceros** | Poco | Acuerdo con familias y farmacias |
| **Tiempo hasta un prototipo** | Menor | Mayor |

**Mi propuesta: empezar por la Residencia.** Los motivos son cuatro:
- el pastillero ya está definido y llega igual cada semana;
- tengo uno real para medir y probar;
- el mecanismo es más sencillo, porque basta con girar;
- se parece al dispensador circular de MyMeds, el TFG en el que me baso.

En el Centro de Día, antes de diseñar, habría que acordar un pastillero común con todas las familias y farmacias, y eso no depende de mí. La opción B no se descarta: el diseño se plantea para poder adaptarse más adelante al pastillero rectangular.

---

# ✉️ Consulta a las trabajadoras sociales

He preparado un **documento sencillo**, sin tecnicismos, que explica las dos opciones, qué aporta cada una, sus dificultades y una comparativa. Se lo he enviado por correo con mi propuesta, para que me ayuden a elegir. Las preguntas que les hago son:
- ¿Qué opción os parece más útil y por qué?
- ¿Estáis de acuerdo con empezar por la Residencia?
- ¿Veis alguna dificultad o necesidad que no haya tenido en cuenta?
- En la Residencia, ¿hay muchas tomas de media pastilla o de un cuarto?
- ¿Sería útil que el aparato entregara las pastillas ya trituradas, cuando el médico o la farmacia lo indiquen?

**Ya confirmado por la Residencia:**
- ✅ Todas las personas reciben el **mismo modelo** de pastillero, preparado siempre por la **misma farmacia**.
- ✅ Están dispuestos a **probar el prototipo**.

---

# 📝 Resumen técnico para el tutor

He reducido el documento técnico de más de 30 páginas a una versión más corta y menos técnica, pensada como propuesta y no como diseño cerrado. Incluye:
- las **dos opciones**, la comparativa y mi propuesta;
- las **inquietudes de los centros** y cómo las resuelve el diseño;
- los **requisitos**, actualizados con las decisiones tomadas;
- el **diseño preliminar** explicado de forma sencilla: funcionamiento, menú de administrador, avisos e informes, etiqueta NFC de instrucciones, triturador, protección de datos y comunicación;
- las **dificultades**, las **cuestiones ya resueltas**, las **decisiones abiertas** y las **preguntas pendientes**.

---

# 🆕 Nuevas ideas y decisiones

### ✂️ ¿Romper por presión o cortar la forma del hueco?
Me he planteado si compensa más romper la lámina empujando el alvéolo o **cortar la forma exacta de cada compartimento**, como un troquel.

| | Romper por presión | Cortar la forma del hueco |
| :--- | :--- | :--- |
| **Mecanismo** | Sencillo (servo + empujador) | Más complejo (cuchilla con forma) |
| **Fuerza sobre la pastilla** | Puede partir pastillas frágiles o fraccionadas | Ninguna: solo se corta la lámina |
| **Restos de lámina** | Pueden caer trozos | La lámina sale entera |
| **Huecos vecinos** | Riesgo de deformarlos | Corte limitado al contorno |
| **Mantenimiento y coste** | Menor | La cuchilla se desgasta; más caro |

Todos los huecos del pastillero circular tienen la misma forma, solo que girada, así que **una sola cuchilla serviría para los 28**. Probaré los dos métodos con el pastillero real antes de decidir. Si hay muchas tomas fraccionadas, el corte gana peso.

### 💶 Coste desglosado
Cada aparato (uno por mesa) cuesta unos **191 €**, con precios de tienda consultados y citados en el documento:

| Partida | Coste |
| :--- | ---: |
| Movimiento (4 motores, controladores y servo) | 53,99 € |
| Estructura (piezas mecánicas y plástico) | 49,99 € |
| Sensores (barrera IR e interruptores) | 33,90 € |
| Control y menú (ESP32 y pantalla táctil) | 29,08 € |
| Triturador (estimado) | 15,00 € |
| Fuente de alimentación | 9,14 € |
| Etiqueta NFC | 0,39 € |
| **Total** | **191,49 €** |

Para la **Residencia** (~60 personas en mesas de 3–4) harían falta **entre 15 y 20 aparatos**, es decir, unos **2.870–3.830 €**, o **2.650–3.530 € sin triturador**. Es el precio de un primer prototipo con piezas sueltas; comprando en cantidad bajaría.

### 🔨 ¿Prescindir del triturador?
Se valora **prescindir del triturador por coste y tiempo**: añade unos 15 € por aparato y un diseño propio que alargaría el TFG. Si se descarta, la Residencia seguiría triturando como ahora y el triturador quedaría como **mejora futura**. La respuesta sobre cuántas pastillas se trituran/cortarán ayudará a decidirlo.

---

# 📌 Pendientes

- [ ] Recibir la respuesta de las trabajadoras sociales y cerrar la elección del centro.
- [ ] Medir el pastillero circular: diámetro, separación y forma de los huecos, y fuerza de rotura.
- [ ] Probar los dos métodos de extracción (presión y corte) con el pastillero real.
- [ ] Decidir si el triturador entra en el prototipo.
- [ ] Confirmar cuántas mesas tiene la Residencia, para ajustar el número de aparatos, su viabilidad futura y costes totales.