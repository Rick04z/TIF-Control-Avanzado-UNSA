# Control de una grúa de dos ejes bajo ráfagas mediante LQR y una política aprendida

**Proyecto final de Sistemas de Control Avanzado — Grupo 13**  
Ingeniería Electrónica, Universidad Nacional de San Agustín de Arequipa (UNSA), 2026.

**Integrantes:** Yuri Samuel Alca Mamani, Ricardo Alexander Zela Furo y Carlos Fernando Ticona Naventa.  
**Docente:** Juan Carlos Cutipa Luque.

Simulación de una grúa de dos ejes con carga suspendida bajo perturbaciones de viento. El modelo dinámico no lineal se obtiene mediante Euler–Lagrange. Un regulador LQR proporciona la orden nominal y el respaldo; una política aprendida por tandas mediante *rollout* y regresión regularizada ajusta las órdenes del puente y del carro. Un filtro de Kalman extendido (EKF) estima los ocho estados. El supervisor y el modelo de variador y frenos aplican las restricciones del accionamiento.

## Descargar el proyecto

Descargue [PENDUIA-TIF.zip](./PENDUIA-TIF.zip) y descomprímalo conservando su estructura de carpetas. Los archivos MATLAB, el modelo Simulink y los anexos se encuentran dentro del paquete; las rutas de la tabla de este README son relativas a la carpeta extraída, no enlaces directos de GitHub.

## Ejecutar la maniobra 310011

Abra la carpeta raíz en **MATLAB R2025b**, con **Simulink** y **Control System Toolbox**, y ejecute:

```matlab
ver_traslado
```

Se abren el diagrama y el visor 3D. En esta maniobra de 500 kg, el viento alcanza 9,42 m/s. Desde los 8,30 s hasta el final, la carga se mantiene a menos de 6 cm del destino, con un balanceo inferior a 1,5° y una rapidez horizontal inferior a 4,5 cm/s. A los 15 s, el error horizontal es 0,99 cm y el balanceo es 0,15°. El informe técnico de esta maniobra se encuentra dentro del paquete, en `Anexos/Informe_TIF_PENDUIA_310011.pdf`.

## Dónde está cada parte

| Para revisar | Archivo |
| --- | --- |
| Abrir la demostración | `ver_traslado.m` |
| Ejecutar el modelo y leer los estados calculados | `penduia.m` |
| Recorrer los bloques de Simulink | `Simulink/grua_traslado_meta.slx` y `Simulink/sfunc_marcha.m` |
| Ver cómo se eligen las dos órdenes y cuándo entra el LQR | `Codigo/politica_industrial.m` |
| Seguir la estimación de las ocho variables | `Codigo/ekf_industrial.m` |
| Revisar el viento, las señales de los sensores y la trayectoria de referencia | `Codigo/Escenario.m` |
| Revisar las ecuaciones de movimiento o el freno y el motor | `Codigo/Planta.m` y `Codigo/Accionamiento.m` |
| Entender el aprendizaje por tandas y su modelo de predicción | `entrenar_politica.m` y `Codigo/Predictor.m` |
| Repetir las pruebas y calcular sus indicadores | `repetir_banco.m` y `Codigo/Ensayos.m` |
| Regenerar la figura, las tablas o la animación | `reproducir_anexos.m` y `Codigo/animar_grua_maritima.m` |
| Cargar las rutas del proyecto y abrir el archivo de datos | `iniciar_proyecto.m` |

## Resultados y anexos

El archivo `Anexos/datos_y_figura.zip` incluye la figura 1 en PDF, las tablas CSV, las trazas de la maniobra 310011, los pesos de las políticas y las ráfagas de referencia. MATLAB extrae los datos automáticamente cuando los necesita. Dentro del ZIP, `Anexos/Tabla_II_310011.csv` compara los cuatro controles de la maniobra principal y `Anexos/resumen_48.csv` recoge los resultados del banco.

```matlab
r = penduia('simular');                 % Ejecutar Simulink sin abrir la animación
penduia('3d');                           % Reproducir las muestras archivadas
[condiciones, caso, banco] = reproducir_anexos();
[resumen, casos, carpeta] = repetir_banco();
```

La figura y las tablas se generan en `Resultados_locales`. El banco usa seis configuraciones y las semillas 310001 a 310048. Para repetir el entrenamiento, ejecute `entrenar_politica('LQR')` desde la política inicial o `entrenar_politica('politica_previa')` desde los pesos guardados al terminar la primera etapa. Cada corrida escribe su propia carpeta de resultados.

## Resultados principales del informe IEEE

El banco compara seis configuraciones en 48 escenarios (288 simulaciones). La comparación principal conserva el mismo accionamiento para ambos controladores.

| Indicador | LQR con variador | Política aprendida con variador |
| --- | ---: | ---: |
| RMSE medio de seguimiento | 176,14 mm | 136,41 mm |
| Pico medio de balanceo | 1,6849° | 1,6501° |
| Escenarios que cumplen los límites de aceleración | 48/48 | 48/48 |

La reducción del RMSE medio es del 22,55 % y la del pico medio de balanceo del 2,07 %. La política no mejora el balanceo en todos los escenarios ni en el peor caso. Los límites de aceleración son 0,22 m/s² en X y 0,20 m/s² en Y.

### Maniobras destacadas

| Indicador | Traslado 310011 | Parada de protección 310008 |
| --- | ---: | ---: |
| Carga | 500 kg | 500 kg |
| RMSE de seguimiento | 56,30 mm | 476,0 mm |
| Error final | 9,93 mm | 539,6 mm |
| Balanceo máximo | 1,0177° | 2,9555° |

En 310008, el informe registra una ráfaga de 19,97 m/s, alarma a los 5 s y estacionamiento a los 6,655 s. La protección interrumpe el traslado; el error final no equivale a un fallo de posicionamiento durante una maniobra normal. Los registros específicos archivados de 310011 se incluyen en el paquete. Para 310008, consulte los resultados del banco y el informe académico.

## Alcance y limitaciones

Los resultados propios corresponden a simulación, no a ensayos físicos ni a una certificación industrial. El modelo supone base fija, carga puntual y cable de longitud constante; no incorpora oleaje, izado simultáneo ni flexibilidad estructural. La mejora observada no demuestra estabilidad global ni optimalidad de la política. Quedan pendientes la repetición integral del entrenamiento, la evaluación fuera del banco y la validación física.

## Referencias

Bibliografía del informe IEEE definitivo entregado, con su numeración original:

1. E. M. Abdel-Rahman, A. H. Nayfeh y Z. N. Masoud, “Dynamics and Control of Cranes: A Review,” *Journal of Vibration and Control*, vol. 9, n.º 7, pp. 863–908, 2003. [DOI](https://doi.org/10.1177/1077546303009007007).
2. D. Bertsekas, “Multiagent Reinforcement Learning: Rollout and Policy Iteration,” *IEEE/CAA Journal of Automatica Sinica*, vol. 8, n.º 2, pp. 249–272, 2021. [DOI](https://doi.org/10.1109/JAS.2021.1003814).
3. MathWorks, “dlqr,” Control System Toolbox, documentación en línea. Consultado: 11 dic. 2026. [Documentación](https://www.mathworks.com/help/control/ref/lti.dlqr.html).
4. G. Welch y G. Bishop, “An Introduction to the Kalman Filter,” University of North Carolina, TR 95-041, actualización: 24 jul. 2006. [Texto completo](https://homepages.inf.ed.ac.uk/rbf/CVonline/LOCAL_COPIES/WELCH/kalman.html).
5. Proyecto PENDUIA, “Código MATLAB/Simulink y registros de simulación,” paquete PENDUIA-TIF, 2026. `Codigo/`, `entrenar_politica.m`, `repetir_banco.m`, `reproducir_anexos.m` y `Anexos/datos_y_figura.zip`. Material del proyecto. [Paquete del proyecto](./PENDUIA-TIF.zip).
6. V. A. Suvorov, M. R. Bahrami, E. E. Akchurin, I. A. Chukalkin, S. A. Ermakov y S. A. Kan, “Anti sway tuned control of gantry cranes,” *SN Applied Sciences*, vol. 3, art. 729, 2021. [DOI](https://doi.org/10.1007/s42452-021-04719-w).
7. Y.-S. Kim, K.-S. Hong y S.-K. Sul, “Anti-Sway Control of Container Cranes: Inclinometer, Observer, and State Feedback,” *International Journal of Control, Automation, and Systems*, vol. 2, n.º 4, pp. 435–449, dic. 2004.
8. R. Nishimoto y R. Kikuuwe, “Position-Commanding Anti-Sway Controller for 2-D Overhead Cranes Under Velocity and Acceleration Constraints,” *IEEE Access*, vol. 11, pp. 35069–35079, 2023. [DOI](https://doi.org/10.1109/ACCESS.2023.3265586).
