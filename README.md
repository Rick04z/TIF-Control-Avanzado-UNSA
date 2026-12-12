# PENDUIA · Grúa puente marítima

Simulación de una grúa de dos ejes con carga suspendida. Una política aprendida por tandas a partir de *rollout* propone las órdenes del puente y del carro. Un filtro de Kalman extendido estima el estado y el LQR actúa como respaldo.

## Ejecutar la maniobra 310011

Abra la carpeta raíz en **MATLAB R2025b**, con **Simulink** y **Control System Toolbox**, y ejecute:

```matlab
ver_traslado
```

Se abren el diagrama y el visor 3D. En esta maniobra de 500 kg, el viento alcanza 9,42 m/s. Desde los 8,30 s hasta el final, la carga se mantiene a menos de 6 cm del destino, con un balanceo inferior a 1,5° y una rapidez horizontal inferior a 4,5 cm/s. A los 15 s, el error horizontal es 0,99 cm y el balanceo es 0,15°. [Informe completo](Anexos/Informe_TIF_PENDUIA_310011.pdf)

## Dónde está cada parte

| Para revisar | Archivo |
| --- | --- |
| Abrir la demostración | [ver_traslado.m](ver_traslado.m) |
| Ejecutar el modelo y leer los estados calculados | [penduia.m](penduia.m) |
| Recorrer los bloques de Simulink | [Modelo 310011](Simulink/grua_traslado_meta.slx) y [función de los bloques](Simulink/sfunc_marcha.m) |
| Ver cómo se eligen las dos órdenes y cuándo entra el LQR | [politica_industrial.m](Codigo/politica_industrial.m) |
| Seguir la estimación de las ocho variables | [ekf_industrial.m](Codigo/ekf_industrial.m) |
| Revisar el viento, las señales de los sensores y la trayectoria de referencia | [Escenario.m](Codigo/Escenario.m) |
| Revisar las ecuaciones de movimiento o el freno y el motor | [Planta.m](Codigo/Planta.m) y [Accionamiento.m](Codigo/Accionamiento.m) |
| Entender el aprendizaje por tandas y su modelo de predicción | [entrenar_politica.m](entrenar_politica.m) y [Predictor.m](Codigo/Predictor.m) |
| Repetir las pruebas y calcular sus indicadores | [repetir_banco.m](repetir_banco.m) y [Ensayos.m](Codigo/Ensayos.m) |
| Regenerar la figura, las tablas o la animación | [reproducir_anexos.m](reproducir_anexos.m) y [animar_grua_maritima.m](Codigo/animar_grua_maritima.m) |
| Cargar las rutas del proyecto y abrir el archivo de datos | [iniciar_proyecto.m](iniciar_proyecto.m) |

## Resultados y anexos

El [anexo de datos y figura](Anexos/datos_y_figura.zip) incluye la figura 1 en PDF, las tablas CSV, las trazas de la maniobra 310011, los pesos de las políticas y las ráfagas de referencia. MATLAB extrae los datos automáticamente cuando los necesita. Dentro del ZIP, `Anexos/Tabla_II_310011.csv` compara los cuatro controles de la maniobra principal y `Anexos/resumen_48.csv` recoge los resultados del banco.

```matlab
r = penduia('simular');                 % Ejecutar Simulink sin abrir la animación
penduia('3d');                           % Reproducir las muestras archivadas
[condiciones, caso, banco] = reproducir_anexos();
[resumen, casos, carpeta] = repetir_banco();
```

La figura y las tablas se generan en `Resultados_locales`. El banco usa seis configuraciones y las semillas 310001 a 310048. Para repetir el entrenamiento, ejecute `entrenar_politica('LQR')` desde la política inicial o `entrenar_politica('politica_previa')` desde los pesos guardados al terminar la primera etapa. Cada corrida escribe su propia carpeta de resultados.

## Referencias

- D. Bertsekas, “Multiagent Reinforcement Learning: Rollout and Policy Iteration,” 2021. [Artículo](https://doi.org/10.1109/JAS.2021.1003814)
- E. M. Abdel-Rahman, A. H. Nayfeh y Z. N. Masoud, “Dynamics and Control of Cranes: A Review,” 2003. [Artículo](https://doi.org/10.1177/1077546303009007007)
