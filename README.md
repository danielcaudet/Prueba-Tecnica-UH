# Análisis de la demanda eléctrica en España (2023-2026)

*Prueba técnica | Daniel Caudet Ruiz*

## Objetivo del proyecto

Analizar el comportamiento de la demanda eléctrica en España, su relación
con los días laborables, festivos y las condiciones meteorológicas,
así como la evolución del peso de la energía solar.

El análisis se ha realizado utilizando Python y SQL.

## Principales conclusiones

- **Demanda eléctrica:** los días de descanso presentan una demanda
  aproximadamente un 14 % inferior a la de los días laborables.

- **Energía solar:** su peso sobre el total ha aumentado del 14,21 %
  en 2023 al 22,40 % en los datos disponibles de 2026.

- **Meteorología:** Bilbao registra el mayor número de días de lluvia
  entre las seis ciudades analizadas, con 611 días.

- **Variaciones de demanda:** el mayor incremento diario se produjo
  el 29 de abril de 2025, con 186,71 GWh adicionales, coincidiendo
  con la recuperación del suministro tras el apagón del día anterior.

## Datos y metodología

El análisis comprende datos eléctricos y meteorológicos del periodo
2023-2026.

Se han utilizado técnicas de filtrado, agrupación, agregación y
comparación temporal en python y SQL para responder a las preguntas de la prueba técnica.

## Tecnologías utilizadas

- Python
- Pandas
- SQL
- Jupyter Notebook
- Visual Studio Code
- GitHub

## Estructura del repositorio

- `data/`: conjuntos de datos utilizados en el análisis.
- `notebooks/`: cuadernos con el código, resultados y conclusiones.
- `docs/`: enunciado y documentación de la prueba técnica.
- `requirements.txt`: dependencias del proyecto.

## Cómo ejecutar el proyecto

Una vez descargado el repositorio, ejecutar desde su carpeta raíz:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Limitaciones y próximos pasos

Los resultados de 2026 deben interpretarse teniendo en cuenta
el periodo disponible.

Como ampliación del análisis, sería interesante profundizar en
la relación entre las condiciones meteorológicas y la demanda
eléctrica, teniendo en cuenta la estacionalidad y las diferencias entre ciudades.

## Uso de inteligencia artificial

Se ha utilizado ChatGPT como herramienta de apoyo para resolver
dudas de sintaxis, interpretar errores de código y mejorar la
presentación y documentación del análisis.