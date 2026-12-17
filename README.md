# Simulador de Viga Rectangular Simplemente Apoyada (Sistema Internacional)

## Qué modela
Este programa está escrito en **Python estándar** (sin librerías externas y sin `try/except`) y sirve para simular cómo se comporta una **viga rectangular apoyada en sus extremos con una carga en el centro**, trabajando en unidades del **Sistema Internacional (SI)**. Fue desarrollado por el **Grupo 11** (*Suarez Sanabria, Juan David; Vaca López, Esteban José; Wilches Salas, Juan Diego* — Mecánica, Mecánica y Civil).

A partir de los datos que el usuario ingresa en el menú interactivo (`P`, `L`, `E`, `rho`, `sigma_adm`, `b`, `h0`, `dh`, `masa_max`, `max_pasos`), el programa:
- Revisa que los números ingresados sean válidos y estén dentro del rango permitido (`leer_numero_rango` acepta decimales, comas, signos y notación científica como `200e9`; `leer_entero_rango` acepta números enteros)
- Simula la viga paso a paso aumentando su altura `h` desde `h0` sumando `dh`, hasta llegar a `max_pasos` o detenerse si la masa supera `masa_max`, revisando en cada paso si cumple con la deflexión permitida (`L / 360.0`), el esfuerzo admisible (`sigma_adm`) y la masa máxima (`masa_max`) con `evaluar_estado` y `simular_viga`
- Identifica cuál de las opciones aptas (`"SI"`) tiene la menor deflexión (`mejor_h` y `mejor_delta`), y registra valores clave como `delta_min`, `delta_max`, `delta_final` y `paso_parada`
- Muestra la lista de alturas cada ciertos pasos (`mostrar_secuencia_alturas`), presenta un resumen y guarda escenarios (opción `4`), y compara los dos últimos escenarios guardados para ver cuál tuvo menor deflexión (`comparar_dos_escenarios`, opción `5`)

## Ecuaciones y criterios
- **Momento de inercia de sección rectangular** (`calcular_inercia(b, h)`):
  `I = (b * h^3) / 12.0` [m^4] *(si `b <= 0` o `h <= 0`, devuelve `0.0`)*
- **Deflexión máxima con carga central en viga simplemente apoyada** (`calcular_deflexion(P, L, E, I)`):
  `delta = (P * L^3) / (48.0 * E * I)` [m] *(si `48.0 * E * I == 0`, devuelve `0.0`)*
- **Esfuerzo normal máximo por flexión** (`calcular_esfuerzo(P, L, h, I)`):
  `sigma = (M_max * c) / I`, donde `M_max = (P * L) / 4.0` y `c = h / 2.0` [Pa] *(si `I == 0`, devuelve `0.0`)*
- **Masa de la viga rectangular** (`calcular_masa(b, h, L, rho)`):
  `m = rho * b * h * L` [kg] *(si `b <= 0`, `h <= 0`, `L <= 0` o `rho <= 0`, devuelve `0.0`)*
- **Criterios de evaluación** (`evaluar_estado` y `simular_viga`):
  - Deflexión máxima permitida: `delta_adm = L / 360.0` [m]
  - Esfuerzo máximo permitido: `sigma_adm` [Pa]
  - Masa máxima permitida: `m_max` / `masa_max` [kg]

## Variables y parámetros
- **Datos de entrada:**
  - `P`: carga puntual aplicada en el centro de la viga [N].
  - `L`: longitud total de la viga entre apoyos [m].
  - `E`: módulo de elasticidad (módulo de Young) del material [Pa].
  - `rho`: densidad del material de la viga [kg/m³].
  - `sigma_adm`: esfuerzo normal máximo admisible del material [Pa].
  - `b`: ancho o base de la sección rectangular [m].
  - `h0`: altura inicial de la sección rectangular en el primer paso [m].
  - `dh`: incremento de altura que se suma en cada paso [m].
  - `masa_max` (o `m_max` en criterios): masa máxima permitida para la viga [kg].
  - `max_pasos`: cantidad máxima de pasos a simular en la iteración [entero].
  - `cada_n`: intervalo de pasos para mostrar la secuencia de alturas en la opción `3` [entero].
- **Variables de cálculo y criterios:**
  - `I`: momento de inercia de área de la sección rectangular [m^4].
  - `delta`: deflexión máxima calculada en el paso actual [m].
  - `delta_adm`: deflexión máxima permitida, definida como `L / 360.0` [m].
  - `sigma`: esfuerzo normal máximo por flexión calculado en el paso actual [Pa].
  - `masa`: masa total de la viga calculada en el paso actual [kg].
  - `momento_max` (`M_max`): momento flector máximo en el centro de la viga, `(P * L) / 4.0` [N·m].
  - `c`: distancia desde el eje neutro hasta la fibra extrema superior/inferior, `h / 2.0` [m].
  - `h`: altura de la sección en el paso correspondiente [m].
- **Resultados y seguimiento de la simulación:**
  - `pasos_ejecutados`: número de pasos completados antes de terminar o detenerse por masa [entero].
  - `mejor_h`: altura `h` correspondiente a la menor deflexión entre las secciones aptas (`"SI"`) [m].
  - `mejor_delta`: menor deflexión registrada entre las secciones que cumplieron todos los criterios [m].
  - `hay_apta`: indica si al menos un paso cumplió con todos los criterios (`True` / `False`).
  - `delta_min`: deflexión mínima registrada durante los pasos ejecutados [m].
  - `delta_max`: deflexión máxima registrada durante los pasos ejecutados [m].
  - `delta_final`: deflexión calculada en el último paso completado [m].
  - `paso_parada`: número de paso en el que se detuvo o finalizó la simulación [entero].
  - `escenarios`: lista de escenarios guardados en el menú para comparar los dos últimos con `comparar_dos_escenarios`.

## Informe: realización del proyecto, cambios en el modelo y uso de IA
- **Cómo se realizó el proyecto:** el programa se armó en un cuaderno de Jupyter usando solo herramientas básicas de Python (sin librerías externas ni `try/except`). Cada función se trabajó con sus pruebas, junto con `probar()` para verificar todo en bloque y `ejecutar_programa()` para manejar el menú interactivo, coordinando avances y commits en el repositorio del grupo
- **Qué cambió respecto al modelo inicial y a la versión de GitHub:**
  - *Frente a la idea inicial de la viga:* el planteamiento base se centraba en calcular la deflexión (`delta_max = (P * L^3) / (48 * E * I)`) y la inercia (`I = (b * h^3) / 12`). A eso se le sumó calcular el esfuerzo por flexión (`sigma = (M_max * c) / I` con `M_max = (P * L) / 4` y `c = h / 2`) y la masa de la viga (`m = rho * b * h * L`), revisar los tres límites a la vez (`delta_adm`, `sigma_adm` y `masa_max`), frenar si se supera la masa máxima y comparar escenarios guardados
  - *Frente a la versión anterior en GitHub:* la nueva versión (`Proyecto viga`) incorpora varios cambios: `calcular_masa` ahora devuelve `0.0` si `b`, `h`, `L` o `rho` son menores o iguales a cero; `leer_numero_rango` y `leer_entero_rango` limpian y validan el formato de entrada (comas, signos, decimales y notación científica `e`/`E`) antes de convertir y muestran mensajes más claros; `simular_viga` informa cuando se detiene por superar `masa_max`, avisa si no se completa ningún paso y devuelve una tupla con 8 valores (`pasos_ejecutados`, `mejor_h`, `mejor_delta`, `hay_apta`, `delta_min`, `delta_max`, `delta_final` y `paso_parada`); `mostrar_secuencia_alturas` añade encabezado y unidad `"m"`; se agrega la función `comparar_dos_escenarios`; el menú pasa de `5` a `6` opciones (con referencias rápidas de acero y aluminio en la opción `1`, resumen completo y guardado de escenarios en la opción `4`, comparación de los dos últimos escenarios en la opción `5` y salida en la opción `6`); y `probar()` consolida `6` casos de prueba con su conteo total
- **Uso de herramientas de IA:** se usó apoyo de IA para ordenar la redacción del `README.md` y revisar ejemplos de prueba y salidas; todo el código fue probado y validado por el equipo
