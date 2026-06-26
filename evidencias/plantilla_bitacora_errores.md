# Bitacora tecnica de errores

## Datos del estudiante

Nombre: [Nombre del estudiante]
Grupo: [Grupo]
Fecha: 2026-06-25
Entorno utilizado: Visual Studio Code, Python 3.x
Sistema operativo: Windows

## Registro de errores corregidos

| Nº | Error encontrado | Mensaje mostrado por Python | Linea o bloque | Causa identificada | Solucion aplicada | Como verifique que funciono |
|---:|---|---|---|---|---|---|
| 1 | Ruta incorrecta de datos y salida | FileNotFoundError al abrir `produccion.csv` o carpeta `outputs` | Bloque 1 | El archivo real se llama `produccion_rural.csv` y la carpeta es `output` | Cambié `DATA_FILE` y `OUTPUT_FILE` a las rutas correctas | Ejecución exitosa del script y prueba final completa |
| 2 | Variable de retorno equivocada en lectura CSV | NameError: name 'registros' is not defined | Bloque 2 | La función llenaba `filas` pero devolvía `registros` | Cambié el return a `filas` | `leer_csv` leyó registros correctamente en las pruebas |
| 3 | Conversión numérica sin manejo de valores inválidos | ValueError por valores vacíos o textos no numéricos | Bloque 3 | La función `float(valor)` no controlaba entradas inválidas | Añadí validación y retorno de None para entradas inválidas | Registros problemáticos fueron clasificados como inválidos |
| 4 | Formato de fecha equivocado | ValueError en `datetime.strptime` | Bloque 4 | El CSV usa `YYYY-MM-DD` y la función esperaba `DD/MM/YYYY` | Actualicé el formato a `%Y-%m-%d` | La limpieza validó fechas correctamente |
| 5 | Nombre de columna incorrecto en limpieza | KeyError: 'cantida' | Bloque 5 | Se referenciaba una columna inexistente | Cambié a `cantidad` y usé `.get()` para seguridad | El script procesó registros sin errores de clave |
| 6 | Lógica de limpieza incorrecta | Registros negativos se trataban como válidos | Bloque 5 | Validación de cantidad y precio no era correcta | Validé valores nulos y negativos antes de marcar válido | Se detectaron 5 registros inválidos y el reporte se generó |
| 7 | Acumulación de totales incorrecta | `cantidad_total` se sobrescribía | Bloque 6 | Se reasignaba en lugar de sumar | Cambié a `+= cantidad` | Totales por producto reflejan las sumas correctas |
| 8 | Variable no definida | NameError: name 'finca_mas_alta' is not defined | Bloque 7 | Se devolvía una variable inexistente | Usé `finca_mayor` en el return | El cálculo de finca con mayor ingreso funcionó |

## Reflexion tecnica

1. ¿Cual fue el error mas dificil de corregir?
     El error más difícil fue identificar las causas combinadas en la limpieza de datos, porque implicaba columnas incorrectas, valores nulos y la validación de fechas.

2. ¿Que aprendiste sobre lectura de errores en la terminal?
     Aprendí que leer el mensaje completo y ubicar la línea exacta ayuda a solucionar el problema más rápido, especialmente con NameError y KeyError.

3. ¿Por que es importante probar despues de cada cambio?
     Porque cada corrección puede impactar otra parte del código; probar en cada paso permite validar que el cambio funcionó y evitar introducir nuevos errores.

4. ¿Que ventaja tiene organizar el proyecto en carpetas?
     Facilita encontrar datos, código, salidas y documentación; además separa responsabilidades y mejora la claridad para quien revisa el proyecto.
